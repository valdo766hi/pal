# Security

Pal is a single-owner application with high trust: an AI agent works on the same machine as your files. This page
lists what Pal enforces and, as importantly, what it does not. Pal is beta software; review it before relying on it
for sensitive work.

## Owner access

- **Setup.** The first owner is created only through a one-time setup token printed on the server's terminal.
  The passphrase must have at least 12 characters and is stored as an scrypt hash. Sign-in admits at most ten
  combined pending attempts and wrong passphrases completed in the last ten minutes. Pending attempts cannot age
  out; successes and internal errors release their slot. This process-local limiter resets on restart.
- **Sessions.** Sessions are random opaque tokens in an `HttpOnly`, `SameSite=Strict` cookie, `Secure` behind
  HTTPS. They are stored only as SHA-256 hashes and expire after 30 days. Signing out also closes that session's
  terminal and browser connections.
- **Requests.** Every request must name Pal's own host (loopback names or the `--public-origin` host), which
  blocks DNS rebinding. Every state-changing request and WebSocket upgrade must come from Pal's exact origin. The UI
  is served with a restrictive Content Security Policy.

## Credentials

- **At rest.** ChatGPT tokens and provider, MCP and program keys are sealed with AES-256-GCM. They are bound to the
  installation and provider, and the key lives in `credentials.key` (mode 0600) outside the database.
- **In the API.** Keys are write-only: no response, page, script, transcript or log contains them. A key echoed
  back in a provider's error message is replaced with `[redacted key]` before it is stored.
- **ChatGPT sign-in** verifies the ID token's signature, issuer, audience, expiry and nonce, and refuses a
  different account than the one connected.
- **No ambient keys.** Pal never reads model keys from its environment. Credentials are never passed to agent
  commands, terminals or local programs, except a local program's own consented key.
- **Diagnostics.** The owner-only diagnostics export (Settings, and a chat's problem notices) holds versions,
  states, counts, request IDs and command exit codes. It also says why work is held and how to recover: a chat's
  blocked input (request ID and cause), stopped admission, Pi's non-fatal reports since start (category, extension,
  task kind and reason) and plugin components that failed to load in that tab. It omits keys, tokens, server
  addresses, commands, outputs and chat or file contents, including attachment names. Free-form provider, workspace
  and Pi errors are not exported: failures use coarse categories, not error bodies. Inspect detailed failures locally;
  review IDs and other metadata before sharing.

## What the agent can do

The model has a single tool, `codemode`. Its scripts run in a QuickJS sandbox with memory, time, output and
call-count limits, and can reach the host only through granted tools. Each tool call is checked against the current
grants, workspace and command-approval mode immediately before it runs.

Each script has one 100-call host budget shared by `tools.*`, `api()`, `searchTools()`, `describeTool()` and
`describeNamespace()`, including rejected calls. Local output, `store()`/`load()` and `ALL_TOOLS` do not consume it.
Pi journals budget rejections in the same order as other results. Changing the call limit or its adapter version
refuses an unfinished replay rather than silently resetting its budget.

- **File tools** resolve real paths and refuse symlink escapes and paths inside Pal's data directory.
  Before reading project content, file tools, previews, Changes, memory and guidance also check the opened file's
  identity against Pal's database, WAL/SHM and credential key. Startup identities remain protected after a rename;
  current private paths cover replacements. Known private identities are refused before open too: closing a
  database alias could release SQLite's locks. Native fff work runs in up to three lazy child processes for that
  reason, with no credentials and a fixed ten-minute external lifetime plus one-second kill grace. This is process
  separation, not a sandbox or native-memory cap. Search snippets are re-read through the file policy before delivery.
  Ordinary project hardlinks remain usable. This does not identify copied secret bytes or every historical private
  object; listings can still show alias metadata. Writes check the revision the agent read. Each write runs in a
  short-lived helper whose working directory is the checked parent folder; relative operations cannot be redirected
  into a replacement folder or symlink.
  Parent/revision/grant changes observed before preparation or publication refuse the write, and unpublished
  temporary files are cleaned up, including when Pal is killed mid-write. These checks are not an atomic
  filesystem snapshot: a parent renamed after the final check can carry the write with the original folder,
  even outside the project. Other programs can also change contents after the last revision check. Reads,
  listings and searches still resolve paths when they run. Nothing serializes or confines other host processes
  or the agent's own shell commands, which run as the same user.
- **Shell commands are not sandboxed.** They run on the host as the user running Pal, starting in the chat's
  working folder. The environment is clean (no Pal secrets or shell profiles). Commands have at most 120 seconds
  and a bounded output, and Stop kills their process group. GNU `timeout` keeps the deadline even if Pal itself
  dies. A command can still do anything that user can: read other files, use the network or change the system.
- **Ask mode** (the default for every chat) shows each command, its folder and timeout, and runs it only after you
  approve that exact request. Denying, stopping or not answering in time means nothing runs. Switching to **Auto** or
  **Full access** never approves a request that is already waiting.
- **Auto mode** lets a decision model skip the card only for a confident "routine" answer, bound to the exact command,
  folder and timeout like your own approval and stored before the command runs, so a restart reuses it without asking
  again. A fixed rule list asks first for common forms of privilege changes, pushes, publishing, recursive deletes
  outside the folder, downloaded scripts, credential paths, Pal's data and system changes. It catches obvious mistakes
  and prompt-injected commands, not everything: Auto is not a sandbox.
- **Read-only mode and worktrees are tool policies, not sandboxes.** They change which tools the agent has and
  which folder it works in. They do not confine shell commands, local programs or other processes.
- **After a crash,** a command or write that may have started is reported as interrupted, never re-run on its own.
- **Compact command output** (opt-in, per chat) runs a command's [rtk](https://github.com/rtk-ai/rtk) equivalent,
  such as `rtk git status` for `git status`, so the model reads condensed output. It applies only to commands that
  ran without an approval (Full access): a command you approved in Ask mode always runs exactly as shown. It also
  never applies when output goes to a file or another program (a pipe, redirect, here-document, command
  substitution or background job), so generated files and calculations stay exact. The receipt shows the command
  that ran. The rewrite is rtk's own and is trusted like any program on PATH; it runs with an empty home, so your
  rtk and agent configuration do not apply, and it is killed at a 5-second deadline, on Stop and on shutdown.
  Without rtk, or without an equivalent, the command runs unchanged.

Treat workspace files, web pages and tool results as untrusted input. They can contain instructions meant for the
model (prompt injection), and Pal never grants them tool permissions or policy authority. AGENTS.md and SKILL.md
metadata, bodies and references are subordinate to core policy and the current user. Source settings grant bounded
document reads, not execution or access to the rest of the home directory. References cannot traverse outside their
skill package or follow source symlinks/hardlinks; Pal's protected paths and retained private inodes remain denied.
Loading does not run bundled scripts, import code, install dependencies or honor permission claims. Later actions
still use existing tool policy and approvals. These checks are not an atomic-filesystem guarantee. Keep Ask mode on
for chats that read content you do not control.

## Internet tools

- **Network policy.** Remote MCP servers must use HTTPS. Connections to loopback, private, link-local and other
  non-public addresses are refused at connect time, after DNS resolution, unless you opt a server into a private
  endpoint. Redirects are refused, and responses and results are size-limited.
- **Tool approval.** You approve exact tool definitions against the displayed catalog digest and connection
  authority. Stale submissions conflict without changing approvals; the UI keeps the old selection for comparison
  and requires review of the current definitions. A changed definition is blocked until approved again, and
  disabling a server or revoking a grant stops calls that are already queued or running.
- **Local MCP programs** are trusted code that runs unsandboxed on the host, like shell commands. Only
  Nix-store executables with exact arguments are accepted, after explicit consent.

## Browser

The project browser currently requires Linux. Native macOS DOM-policy fixtures do not provide a production
macOS browser sandbox.

- **Sandbox.** Each project browser runs Chromium with its own sandbox inside bubblewrap, with every namespace
  unshared. It sees only the read-only Nix store, a private `/tmp` and its profile, and has no network at all.
- **Egress.** Its only way out is a broker on the host that resolves each destination itself and connects only to
  public addresses on ports 80 and 443. This applies to every connection, including redirects and subresources.
- **Resources.** A `systemd-run --user` scope limits memory, tasks and CPU. Without one, the browser does not
  start.
- **Privacy.** Frames go only to your browser and are never stored. Nothing records screenshots, traces, HAR files
  or your input.
- **Agent handoff.**
  - The agent uses the browser only after you hand control over, and you can take it back at any time.
  - It sees bounded page text, not your frames, and acts only on elements it has just inspected.
  - Every action still needs exact owner approval, including in Full access mode.
  - Native password/email inputs and known credential cues (autocomplete, names, labels and placeholders for
    usernames, passwords, PIN/OTP codes, API keys, tokens and payment-card fields) require owner control. This also
    covers hidden/offscreen declarations and multi-step email/OTP forms.
  - Editable/custom textbox widgets, frames/embedded documents, open shadow roots, custom elements and oversized
    DOMs or field metadata conservatively require the owner. Their page text, title and targets are withheld.
  - Native input, textarea and select values are not read for observations. Public text fields remain available
    through freshly inspected targets; privacy and target metadata are rechecked before a DOM action.

These are bounded, English-cue/DOM heuristics, **not universal credential recognition or data-loss prevention**.
Canvas controls, closed shadow roots on ordinary elements, unusual/localized semantics and secrets copied into
ordinary page text may not be recognized. Closed/inaccessible widget interiors are not inspected or offered as
input targets. Keep sensitive pages under owner control; do not hand them to the agent based only on a detection
result. Privacy heuristics are separate from the enforced network/process isolation above.

### macOS adapter gate

No macOS browser adapter is qualified yet. Keep the feature unavailable rather than substitute a proxy-only
browser or remove Chromium's sandbox. The candidates have different proof obligations:

- **Native helper:** prove restricted filesystem visibility, broker-only egress, whole-process-tree resource bounds
  and cleanup after controller death. Chromium's own sandbox alone does not establish these outer guarantees.
- **Optional hardware VM:** requires a virtualization-capable native test host. Prove per-project storage, no host
  data/key mounts, broker-only guest I/O, bounded host resources and orphan cleanup; a guest RAM setting is not an
  aggregate host-memory limit. Native framework eligibility is only a prerequisite, not security evidence.
- **QEMU software emulation:** [TCG runs on macOS](https://www.qemu.org/docs/master/system/introduction.html), but
  QEMU's [security policy](https://www.qemu.org/docs/master/system/security.html) explicitly excludes TCG guest
  isolation guarantees. Do not use it alone as the security boundary. QEMU also documents effectively unbounded
  worst-case host memory and privileged monitor interfaces; neither fixed guest RAM nor an exposed monitor is an
  acceptable replacement for host policy.

Choose an adapter only after native tests demonstrate the same confinement, approvals, resource limits and crash
recovery as Linux, and measure its startup/memory/install cost. Chat, DOM-policy or VM boot fixtures alone cannot
qualify it. Any VM experiment needs a reviewed plan before it starts; no mechanism is selected by this comparison.

#### Evidence: a Seatbelt outer sandbox disables Chromium's own

An outer Seatbelt profile (`sandbox-exec`, the native helper's obvious mechanism) cannot wrap Chromium with its
sandbox enabled, so it cannot serve as the native helper. Measured on macOS 26.5.2 (25F84), arm64, with the
pinned `chrome-headless-shell` revision 1217 (147.0.7727.15) from nixpkgs, rendering a `data:` page:

| Outer sandbox | Chromium sandbox on | Chromium `--no-sandbox` (control only) |
| ------------------------------------------ | ------------------------------------------------------------- | --------------------------------------- |
| none | renders | — |
| `(version 1)(allow default)` | every child fails: `sandbox initialization failed: Operation not permitted` | renders |
| `(allow default)(deny network*)`, or one `file-read*` denial | same failure | — |

The cause is below Chromium. A process already confined by Seatbelt may still apply an allow-default profile,
but applying a deny-default profile fails with `EPERM`, even when the outer profile allows everything:

| `sandbox_compile_string` + `sandbox_apply` of | Unconfined | Inside `sandbox-exec` with `(allow default)` |
| ---------------------------------------------------------------- | ---------- | -------------------------------------------- |
| `(version 1)(allow default)` | 0 | 0 |
| `(version 1)(deny default)(allow process*)(allow file-read*)` | 0 | -1, `Operation not permitted` |

Chromium's macOS child profiles are deny-default, so the only way to run Chromium under an outer Seatbelt profile is
`--no-sandbox`, which this gate forbids. Remaining native-helper candidates must confine Chromium without applying
Seatbelt to it, for example a dedicated unprivileged account with per-user packet filtering and launchd resource
limits; that needs host administration and its own reviewed plan, and is untested here. The hardware-VM row is
unaffected. To reproduce: compile a few lines of C that call `sandbox_compile_string` and `sandbox_apply` (from
`libsandbox`) with each profile above, and run them directly and under `sandbox-exec` with an allow-default profile.

## Not covered

- Other processes running as the same user can read Pal's data directory.
- Pal keeps history: forgetting a memory or removing a chat hides it from future use but does not erase existing
  records or backups.
- Exposing Pal over plain HTTP outside a trusted private network leaks the passphrase and session.
- Real-site multi-factor sign-in, passkeys and native dialogs in the browser are not promised to work.

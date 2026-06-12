# Research: sources/linux/security/apparmor/task.c

## Purpose
`task.c` implements AppArmor task-label operations and task-related mediation. It gets labels from other tasks, changes the current task label, manages on-exec and hat transitions, restores previous hats, mediates ptrace between labels, and checks user namespace creation permissions.

## Important APIs/Data Structures
- `aa_get_task_label()`, `aa_replace_current_label()`, `aa_set_current_onexec()`, `aa_set_current_hat()`, and `aa_restore_previous_label()` manage task confinement state.
- `struct aa_task_ctx` stores previous hat label, token, onexec label, stack flag, and no-new-privs label state.
- `aa_may_ptrace()` mediates tracer and tracee labels with directional permissions.
- `aa_profile_ns_perm()` checks namespace-related permissions such as `AA_USERNS_CREATE`.
- Audit callbacks `audit_ptrace_cb()` and `audit_ns_cb()` format task-specific audit fields.

## Control Flow
Label replacement prepares new credentials, refreshes stale no-new-privs labels, clears transition state when entering unconfined or another namespace, swaps the credential label with careful reference ordering, and commits credentials. Hat entry stores the previous label and token on first entry, validates the token on nested changes, sets the new hat label, and clears onexec state. Hat restore requires a matching token and resets transition context.

Ptrace mediation runs `xcheck_labels()` so both tracer-side and tracee-side profiles can enforce policy. Profiles with explicit ptrace mediation match peer labels; older profiles fall back to `CAP_SYS_PTRACE` unless tracing self. Namespace permission checks look up class permissions and include the current executable path in audit output when available.

## Dependencies
- Kernel credential preparation/commit, task credential RCU access, ptrace constants, and executable file lookup.
- AppArmor credential, label, path, audit, and policy helpers.
- `aa_path_name()` for executable path audit during namespace permission failures.

## Integration Points
- Called by AppArmor domain transition, procattr change_hat handling, ptrace hooks, and user namespace creation hooks.
- Pivot-root mediation in `mount.c` uses `aa_replace_current_label()`.
- Resource, secid, and audit code rely on newest task labels.

## Risks
- Credential changes require `current_cred() == current_real_cred()`; otherwise label replacement returns `-EBUSY`.
- Hat token handling is security-critical because it controls restoration to previous confinement.
- Reference ordering around label proxies prevents dropping the only valid label reference during replacement races.
- `get_current_exe_path()` must release both file and path references; errors while resolving path affect audit quality.
- Ptrace checks must preserve directional semantics for tracer and tracee permissions.

## Test/Build Signals
- Build coverage requires AppArmor task and ptrace mediation.
- Runtime audit records show ptrace requested/denied masks, peer labels, userns create requests, and optional executable paths.
- Tests should cover label replacement, unconfined and cross-namespace clearing, hat enter/restore token behavior, ptrace explicit policy versus capability fallback, and user namespace permission auditing.

# Research: sources/linux/security/apparmor/domain.c

## Purpose

`domain.c` implements AppArmor policy attachment and domain transitions. It decides profile transitions during `exec`, handles `change_hat`, `change_profile`, `change_onexec`, stacked labels, xattr attachment checks, ptrace/no-new-privs restrictions, and conflict/fallback behavior.

## Important APIs and Data Structures

- Exec transition entry point: `apparmor_bprm_creds_for_exec()`.
- Self-directed transition entry points: `aa_change_hat()` and `aa_change_profile()`.
- Attachment/transition helpers include `find_attach()`, `aa_xattrs_match()`, `x_table_lookup()`, `x_to_label()`, `profile_transition()`, `profile_onexec()`, and `handle_onexec()`.
- Label permission matching is handled by `label_compound_match()`, `label_components_match()`, `label_match()`, and `change_profile_perms()`.
- Safety helpers include `may_change_ptraced_domain()`, no-new-privs subset checks through `ctx->nnp`, and conflict strings for attachment ambiguity.

## Control Flow

On exec, `apparmor_bprm_creds_for_exec()` obtains the newest current label, records the no-new-privs baseline when needed, resolves the executable path, and either applies pending onexec transitions or builds per-profile transitions through `profile_transition()`. Transition resolution matches file permissions, converts xindex values to labels, handles inherit/unconfined fallbacks, may create learning profiles in complain mode, sets secure-exec flags for unsafe transitions, checks no-new-privs and ptrace constraints, then installs the new cred label.

`aa_change_hat()` finds a compatible hat across in-scope profiles or restores the previous label using a token. `aa_change_profile()` parses a target label, checks change permissions, optionally converts restricted unprivileged unconfined changes into stacking, validates ptrace/no-new-privs constraints, and either changes immediately or stores an onexec target.

## Dependencies

The file depends on binprm/exec structures, VFS path and xattr APIs, credentials, user namespaces, ptrace, personality flags, AppArmor policy namespaces, labels, file/path matching, audit, apparmorfs, and IPC ptrace mediation.

## Integration Points

It is AppArmor's exec hook implementation and backs userspace profile-change interfaces. It consumes file-policy DFA transition indexes produced by policy unpacking and produces labels installed on task credentials. It uses `file.c` auditing and policy namespace/profile lookup helpers.

## Risks

Domain transition mistakes can either bypass confinement or block legitimate execs. Conflict handling in `find_attach()` must avoid ambiguous attachments. Xattr matching sleeps and must account for policy revision races. No-new-privs and ptrace checks are security-critical. Label construction across namespaces and stacks is complex, especially with complain-mode learning profiles and fallback transitions.

## Test and Build Signals

Signals include correct exec transitions for ix/px/cx/nx/ux-style policies, conflict denial or audited fallback, xattr-conditioned attachment, `AT_SECURE` behavior, no-new-privs subset enforcement, ptrace transition denial, change_hat token handling, change_profile/onexec behavior, and profile learning in complain mode. Regression tests should exercise stacked labels and namespace visibility.

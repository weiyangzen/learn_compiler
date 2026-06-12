# Research: sources/linux/security/apparmor/ipc.c

## Purpose
This file implements AppArmor signal mediation. It maps Linux signal numbers into AppArmor's internal signal namespace, checks sender and receiver policy, and emits signal-specific audit records.

## Important APIs/data structures
`map_signal_num()` converts Linux signal numbers to internal IDs, using `SIGRT_BASE` for real-time signals and `SIGUNKNOWN` for unsupported values. `audit_signal_mask()` turns `MAY_READ`/`MAY_WRITE` into receive/send strings. `audit_signal_cb()` emits requested/denied masks, signal names, real-time offsets, unknown signal numbers, and peer labels. `profile_signal_perm()` performs a single profile-to-peer check. `aa_may_signal()` is the exported bidirectional mediation entry point.

## Control flow
`aa_may_signal()` initializes audit data with class `AA_CLASS_SIGNAL`, maps the signal, stores the original signal number, then runs `xcheck_labels()` over sender and target labels. The sender side checks `MAY_WRITE`; the target side checks `MAY_READ`. `profile_signal_perm()` skips unconfined profiles, finds the ruleset's signal mediation state, transitions the policy DFA by the mapped signal ID, matches the peer label, applies profile modes, and calls `aa_check_perms()` with the signal audit callback.

## Dependencies
The implementation includes audit, capability, credential, policy, IPC, and signal-name headers. It depends on permission macros from `task.h` through included policy/perms paths, DFA matching via policy rules, and label audit formatting.

## Integration points
`lsm.c` calls `aa_may_signal()` from `apparmor_task_kill()`. `sig_names.h` supplies `sig_map` and `sig_names`. `perms.h` supplies `xcheck_labels()` and `aa_check_perms()` behavior. Audit operation `OP_SIGNAL` comes from `audit.h`.

## Risks
Signal mediation is bidirectional; dropping either the send or receive check would underenforce policy. Real-time signals are represented by computed IDs rather than table entries, so audit formatting must keep them distinct. If a ruleset lacks `AA_CLASS_SIGNAL` mediation, the function allows the signal for that profile.

## Test/build signals
Runtime signals include denials for disallowed signal sends, receive-side denials when target policy rejects, correct audit peer labels, correct `unknown(N)` output for unmapped signals, and `rtmin+N` output for real-time signals. Build signals are successful linkage of `aa_may_signal()` into the task kill hook.

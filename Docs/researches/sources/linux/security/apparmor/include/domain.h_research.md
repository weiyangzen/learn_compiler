# Research: sources/linux/security/apparmor/include/domain.h

## Purpose
This header declares AppArmor domain-transition operations: exec-time credential transitions, change-hat, change-profile, on-exec changes, and label stacking. It is the interface for moving a task between confinement domains.

## Important APIs/data structures
The `AA_CHANGE_*` flags describe transition mode: test-only, child lookup, on-exec transition, and stack transition. `x_table_lookup()` resolves an execution transition index within a profile to a destination label/name. `apparmor_bprm_creds_for_exec()` is the exec hook entry point. `aa_change_hat()` and `aa_change_profile()` implement user-requested transitions.

## Control flow
Exec flow enters through `apparmor_bprm_creds_for_exec()`, which prepares credentials for the target binary according to profile transition rules. Runtime attribute writes flow through `aa_change_hat()` or `aa_change_profile()` with flags selected by `/proc` or LSM attribute commands. Test flags request permission evaluation without committing a label change.

## Dependencies
It includes Linux binary-format definitions and AppArmor `label.h`. It references `aa_profile`, `aa_label`, and `linux_binprm`.

## Integration points
`lsm.c` registers `apparmor_bprm_creds_for_exec()` as the `bprm_creds_for_exec` hook and calls `aa_change_profile()`/`aa_change_hat()` from process-attribute setters. `file.h` defines execution-index bit layout used by transition lookup. `task.h` stores `onexec`, `previous`, and transition token state.

## Risks
Transition flags combine behavior, so invalid flag combinations can accidentally test, defer, stack, or commit the wrong transition. Exec transition lookup depends on xindex encoding remaining consistent with `file.h` and policy unpacking. Change-hat token handling must preserve return security.

## Test/build signals
Build signals are bprm hook registration and process-attribute command compilation. Runtime signals include successful profile transitions on exec, correct `changehat`/`permhat` and `changeprofile`/`permprofile` behavior, and cleanup of transitional task state after credentials are committed.

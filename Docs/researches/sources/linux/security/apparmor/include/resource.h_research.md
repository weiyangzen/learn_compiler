# Research: sources/linux/security/apparmor/include/resource.h

## Purpose
This header declares AppArmor resource-limit mediation. It lets profiles constrain task rlimits and apply profile-specific hard-limit transitions.

## Important APIs/data structures
`struct aa_rlimit` stores a bitmask of controlled limits and an array of `struct rlimit` values indexed by Linux resource number. `aa_sfs_entry_rlimit[]` exposes rlimit feature data through apparmorfs. `aa_map_resource()` maps Linux resource IDs into AppArmor policy IDs. `aa_task_setrlimit()` mediates a requested limit change. `__aa_transition_rlimits()` applies limits during label transition.

## Control flow
Setrlimit flow obtains the current label, skips unconfined labels, and calls `aa_task_setrlimit()` with the target task and new limit. Exec/domain-transition flow calls `__aa_transition_rlimits()` after a label change is committed to reset soft limits and enforce profile hard limits.

## Dependencies
It includes Linux resource and scheduler headers plus `apparmorfs.h`. It references `aa_profile`, `aa_label`, `task_struct`, and `struct rlimit`.

## Integration points
`policy.h` embeds `struct aa_rlimit` in each ruleset. `lsm.c` uses the interface in `apparmor_task_setrlimit()` and `apparmor_bprm_committing_creds()`. Audit data has an rlimit branch for resource-specific records.

## Risks
Resource ID mapping must track kernel `RLIM_*` constants. Transition-time limit application can surprise tasks if old and new labels differ, so it must happen only after a real profile transition. Cleanup is currently a no-op; adding dynamic rlimit rule members would require updating it.

## Test/build signals
Runtime signals include denials/audits for disallowed `setrlimit`, successful allowed changes, and expected hard-limit changes after exec transitions into profiles with rlimit rules.

# Research: sources/linux/include/linux/lsm_hooks.h

## Purpose
Declares the core Linux Security Module registration structures, static-call tables, hook list entries, LSM identity metadata, blob sizing, and helper macros.

## Important APIs/Data Structures
`union security_list_options` is generated from `lsm_hook_defs.h`. `struct lsm_static_call` and `struct lsm_static_calls_table` model per-hook static-call dispatch. `struct lsm_id` identifies an LSM by name and UAPI ID. `struct security_hook_list` stores static-call slots, callback union, and owning LSM ID. `struct lsm_blob_sizes` declares per-object security blob requirements. `struct lsm_info` describes an LSM and its init callbacks. Macros include `LSM_HOOK_INIT`, `DEFINE_LSM`, and `DEFINE_EARLY_LSM`.

## Control Flow
LSM implementations declare `security_hook_list` arrays using `LSM_HOOK_INIT`, define `lsm_info` records in special init sections, and call `security_add_hooks`. During initialization, callbacks are copied into static-call tables so dispatch can jump directly to active hooks.

## Dependencies
Includes UAPI LSM IDs, `security.h`, init, rculist, xattr, static call, unroll, jump label, and `lsm_count.h`; also includes `lsm_hook_defs.h` with a local `LSM_HOOK` definition.

## Integration Points
Central to the security framework. It links LSM modules to generated hook dispatch, blob allocation sizing, init ordering, xattr slot allocation, and UAPI identity.

## Risks
`MAX_LSM_COUNT` must match possible active hooks or static-call arrays can be under-sized. Hook initialization must point `.scalls` to the matching table member. Init-section macros rely on linker section handling.

## Test/Build Signals
Build all major LSM combinations and static-call configurations. Runtime signals include correct LSM ordering, hook registration, blob allocation sizes, and xattr slot accounting.

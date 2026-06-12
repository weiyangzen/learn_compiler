# Research: sources/linux/security/lsm_init.c

## Purpose
This file implements Linux Security Module ordering, selection, blob sizing, hook registration, and staged initcall execution. It is the core initialization coordinator for built-in and early LSMs.

## Important APIs/Data Structures
- `__start_lsm_info`/`__end_lsm_info` and early counterparts delimit linker-provided LSM descriptors.
- `lsm_order[]`, `lsm_active_cnt`, `lsm_idlist[]`, and `lsm_exclusive` track enabled LSMs.
- `lsm_order_parse()` applies `CONFIG_LSM`, `lsm=`, and legacy `security=` ordering.
- `lsm_prepare()` aggregates per-LSM blob sizes and offsets.
- `security_add_hooks()` installs hook static calls for each LSM hook list entry.
- `lsm_initcall(level)` runs optional staged initcalls.

## Control Flow
Early initialization enables and initializes early LSMs first. Main `security_init()` logs debug information when requested, parses LSM order, prepares blob sizes, creates blob caches, allocates initial current-task blobs, and initializes non-early enabled LSMs. Later initcall functions run per-LSM staged callbacks from pure through late, with the core stage also initializing securityfs and the late stage notifying listeners that all LSMs have started.

## Dependencies
The file depends on linker sections populated by `DEFINE_LSM`/`DEFINE_EARLY_LSM`, static call infrastructure, slab cache creation, credential/task blob allocators, securityfs, and notifier APIs.

## Integration Points
Every built-in LSM registers through this framework. `security_add_hooks()` is used by individual modules such as LoadPin, Lockdown, SafeSetID, and Landlock. `lsm_list_modules()` reads `lsm_active_cnt` and `lsm_idlist[]`.

## Risks
Ordering semantics are subtle, especially interaction between `lsm=`, legacy `security=`, first/last ordering, and exclusive LSM flags. Blob offset calculation must stay aligned and stable before object allocation begins. Exhausting static call slots panics the kernel.

## Test/Build Signals
Test boot configurations with default `CONFIG_LSM`, explicit `lsm=`, legacy `security=`, exclusive LSM conflicts, early LSMs, and `lsm.debug`. Build should validate blob-size fields for all configured LSMs and all initcall stage callbacks.

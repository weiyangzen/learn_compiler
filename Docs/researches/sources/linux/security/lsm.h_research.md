# Research: sources/linux/security/lsm.h

## Purpose
This internal header declares shared state and helper interfaces for the Linux Security Module framework initialization code.

## Important APIs/Data Structures
- `lsm_debug` controls initialization debug printing through `lsm_pr_dbg()`.
- `lsm_active_cnt` and `lsm_idlist[]` expose the active LSM list.
- `blob_sizes` records aggregate per-object security blob sizes.
- `lsm_file_cache`, `lsm_backing_file_cache`, and `lsm_inode_cache` are blob caches.
- `lsm_cred_alloc()` and `lsm_task_alloc()` allocate initial security blobs.

## Control Flow
The header has no runtime control flow. Its macros wrap printk behavior, and its declarations are consumed by initialization and syscall files.

## Dependencies
It includes printk, LSM hook, and LSM count headers. `securityfs_init()` is declared conditionally on `CONFIG_SECURITYFS`, with a stub returning success otherwise.

## Integration Points
`lsm_init.c` uses these declarations for ordering, blob sizing, cache creation, and securityfs init. `lsm_syscalls.c` uses the active LSM count and ID list for `lsm_list_modules`.

## Risks
This header is internal but central: changes to blob state declarations or allocation prototypes affect many LSM initialization paths. Debug macros must stay safe before full initialization.

## Test/Build Signals
Compilation across `CONFIG_SECURITYFS` enabled and disabled verifies the stub and declaration paths. Runtime `lsm.debug` output indirectly exercises the debug macros and exported state.

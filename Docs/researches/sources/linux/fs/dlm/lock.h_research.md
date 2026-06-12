# Research: sources/linux/fs/dlm/lock.h

## Purpose

`lock.h` declares the cross-file interface to the DLM lock manager implemented in `lock.c`. It exposes lock debugging, receive entry points, compatibility checks, RSB/LKB lifetime helpers, recovery hooks, userspace lock helpers, and small inline helpers for master checks and RSB spin locking.

## Important APIs/data structures

- Debug/inspection declarations: `dlm_dump_rsb()`, `dlm_dump_rsb_name()`, and `dlm_print_lkb()`.
- Message receive declarations: `dlm_receive_buffer()` and `dlm_receive_message_saved()`.
- Lock-mode helper: `dlm_modes_compat()`.
- Lifetime helpers: `free_inactive_rsb()`, `dlm_put_rsb()`, `dlm_hold_rsb()`, and `dlm_put_lkb()`.
- Recovery synchronization and timer hooks: `dlm_lock_recovery_try()`, `dlm_lock_recovery()`, `dlm_unlock_recovery()`, `dlm_rsb_scan()`, and `resume_scan_timer()`.
- Directory/master lookup hooks: `dlm_master_lookup()` and `dlm_search_rsb_tree()`.
- Recovery lock-transfer hooks: `dlm_recover_purge()`, `dlm_purge_mstcpy_locks()`, `dlm_recover_grant()`, `dlm_recover_waiters_pre()`, `dlm_recover_waiters_post()`, `dlm_recover_master_copy()`, and `dlm_recover_process_copy()`.
- Userspace lock helpers and debug injection helpers are declared for user-device and debugfs integration.
- Inline helpers: `is_master()`, `lock_rsb()`, and `unlock_rsb()`.

## Control flow

The header does not implement the lock pipeline, but it divides the lock manager into callable surfaces. Recovery code uses the recovery declarations before and after membership changes. Transport code uses the receive declarations when packets arrive. User-device code uses the `dlm_user_*()` functions to adapt userspace requests to core locking. Debugfs uses debug add functions. Most direct RSB manipulation by other files should go through the declared lifetime and locking helpers.

## Dependencies

The declarations require the DLM internal structures, `struct timer_list`, `struct rhashtable`, `struct list_head`, `struct dlm_rcom`, and userspace lock types to be visible. In practice, including files include `dlm_internal.h` first. Inline functions depend on the `res_nodeid` convention in `struct dlm_rsb` and Linux spinlock helpers.

## Integration points

- `debug_fs.c` uses print helpers, recovery try-lock helpers, and debug add helpers.
- `dir.c` uses `dlm_master_lookup()` and `dlm_search_rsb_tree()`.
- `lockspace.c` uses `dlm_rsb_scan()` for timer setup, `resume_scan_timer()` during lockspace operation, and recovery/lifetime helpers during release.
- Recovery and RCOM code outside this subset use the declared recovery-copy and waiter functions.

## Risks

- `is_master()` encodes the legacy rule that `res_nodeid == 0` means local master and warns on unknown `-1`; callers must not confuse it with `res_master_nodeid`.
- `lock_rsb()` and `unlock_rsb()` are raw bottom-half-safe spinlock wrappers, so callers must already know the valid lifetime and lock ordering for the RSB.
- This header exposes broad internals, making it easy for other files to bypass higher-level invariants if they call helpers in the wrong recovery or locking context.

## Test/build signals

Build signals are successful compilation of all DLM files that include `lock.h` and no mismatches with `lock.c` definitions. Runtime signals include lockdep-clean use of `lock_rsb()`/`unlock_rsb()`, recovery code calling waiter hooks in the expected order, and debugfs/user paths resolving all declared helper functions.


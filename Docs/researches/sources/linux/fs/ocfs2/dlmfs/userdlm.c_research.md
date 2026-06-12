# Research: sources/linux/fs/ocfs2/dlmfs/userdlm.c

## Purpose

`userdlm.c` implements the locking logic behind `ocfs2_dlmfs`. It adapts OCFS2 stack-glue DLM operations to file-based userspace locks, maintains holder counts for PR/EX opens, handles AST/BAST/unlock AST callbacks, performs asynchronous downconverts on BAST, manages LVB access, and connects/disconnects dlmfs domains to the OCFS2 cluster stack.

## Important APIs/Data Structures

- Public lock helpers: `user_dlm_lock_res_init()`, `user_dlm_cluster_lock()`, `user_dlm_cluster_unlock()`, `user_dlm_destroy_lock()`, `user_dlm_write_lvb()`, and `user_dlm_read_lvb()`.
- Cluster registration: `user_dlm_set_locking_protocol()`, `user_dlm_register()`, and `user_dlm_unregister()`.
- Callback protocol: `user_dlm_lproto` binds `user_ast()`, `user_bast()`, and `user_unlock_ast()` to the OCFS2 locking protocol.
- Lock state: `struct user_lock_res` fields `l_flags`, `l_level`, `l_requested`, `l_blocking`, holder counts, `l_lksb`, `l_event`, and `l_work`.
- Workqueue path: `__user_dlm_queue_lockres()`, `__user_dlm_cond_queue_lockres()`, and `user_dlm_unblock_lock()` schedule and run BAST-driven downconverts on `user_dlm_worker`.

## Control Flow

`user_dlm_lock_res_init()` zeroes a lock resource, initializes its spinlock and wait queue, sets current/requested/blocking levels to IV, and copies the lock name from the dentry. `user_dlm_register()` connects a dlmfs domain with `ocfs2_cluster_connect_agnostic()` using the static locking protocol, while `user_dlm_unregister()` disconnects it.

`user_dlm_cluster_lock()` validates PR/EX requests and loops until it can either increment a compatible local holder count or issue an OCFS2 DLM lock/convert. It waits if another upconvert is busy or if the lock is blocked by a BAST at an incompatible requested level. Upconverts set `USER_LOCK_BUSY`, set `l_requested`, include `DLM_LKF_VALBLK`, optionally include `DLM_LKF_CONVERT`, call `ocfs2_dlm_lock()`, and wait for `user_ast()` to clear busy state before retrying the holder-count path.

`user_ast()` handles successful grant/convert completion by updating `l_level`, clearing `l_requested`, setting `USER_LOCK_ATTACHED`, clearing `USER_LOCK_BUSY`, and clearing blocked state when a downconvert satisfies the blocking level. It wakes `l_event`.

`user_bast()` records the highest blocking level, sets `USER_LOCK_BLOCKED`, queues `user_dlm_unblock_lock()`, and wakes waiters/pollers. The unblock worker checks teardown, busy/cancel state, holder compatibility, and either exits or issues a cancel/downconvert request. If a request is busy, it marks `USER_LOCK_IN_CANCEL` and calls `ocfs2_dlm_unlock(..., DLM_LKF_CANCEL)`. If holders permit downconvert, it chooses the highest compatible level and calls `ocfs2_dlm_lock(..., DLM_LKF_CONVERT | DLM_LKF_VALBLK)`.

`user_dlm_cluster_unlock()` decrements PR/EX holder counts and conditionally queues a downconvert if the lock is blocked and the last incompatible local holder disappeared. `user_dlm_destroy_lock()` enters teardown, waits out busy operations, rejects destruction with holders, and if attached calls `ocfs2_dlm_unlock(..., DLM_LKF_VALBLK)` before waiting for `user_unlock_ast()` to finish. LVB reads/writes are protected by `l_lock` and require at least PR for read and EX for write.

## Dependencies

- Kernel primitives: spinlocks, wait queues, workqueues, inode references, signal handling, and module/kernel types.
- OCFS2 stack glue: `ocfs2_dlm_lock()`, `ocfs2_dlm_unlock()`, `ocfs2_dlm_lock_status()`, `ocfs2_dlm_lvb()`, `ocfs2_dlm_lvb_valid()`, `ocfs2_cluster_connect_agnostic()`, `ocfs2_cluster_disconnect()`, and locking protocol version helpers.
- `userdlm.h` supplies lock flags, `struct user_lock_res`, `struct dlmfs_inode_private`, `DLMFS_I()`, and the externally allocated `user_dlm_worker`.
- `dlmfs.c` supplies inode/domain lifecycle and calls these functions from VFS operations.

## Integration Points

- Bridges file opens/closes in `dlmfs.c` to cluster DLM lock acquisition and local holder accounting.
- Uses inode references around queued work so a lock inode cannot disappear while a BAST-triggered downconvert is pending.
- Propagates BAST state to `dlmfs_file_poll()` through `USER_LOCK_BLOCKED` and `l_event`.
- Registers a no-op recovery callback because dlmfs users ignore cluster recovery events directly and rely on DLM lock behavior instead.

## Risks

- Holder counts and DLM levels are separate. Bugs that skip `user_dlm_inc_holders()` or `user_dlm_dec_holders()` can cause premature downconvert or permanent busy/unlink failures.
- Downconvert/cancel races are subtle: `USER_LOCK_BUSY`, `USER_LOCK_IN_CANCEL`, `USER_LOCK_QUEUED`, and `USER_LOCK_BLOCKED` must be updated under `l_lock` in the expected order.
- The file assumes only EX, PR, and NL/IV compatibility in `user_highest_compat_lock_level()`; adding more lock modes would require revisiting the policy.
- Destroy teardown must avoid new acquisitions while waiting for busy operations. Clearing teardown on error reopens the lockres and must match actual DLM state.
- LVB helpers use `BUG_ON()` for insufficient lock level, so VFS or caller mistakes become kernel faults rather than recoverable errors.

## Test/Build Signals

- Build checks should verify the composite `ocfs2_dlmfs.o` links against stack-glue symbols and the global `user_dlm_worker`.
- Lock tests should cover first PR/EX acquisition, PR sharing, EX exclusion, upconvert with `DLM_LKF_CONVERT`, noqueue failures, signal interruption, and wait behavior while busy or blocked.
- BAST tests should hold local PR/EX descriptors, request incompatible locks from another node, observe `USER_LOCK_BLOCKED`, poll wakeup, cancel of in-flight upconvert, and downconvert after holders release.
- Teardown tests should cover unlink with active holders returning busy, destroy of unattached locks, destroy after attached lock, unlock AST completion, and retry after DLM unlock errors.
- LVB tests should verify valid read after PR/EX grant, write only while EX is held, propagation through `DLM_LKF_VALBLK`, and invalid-LVB read returning no data to `dlmfs.c`.

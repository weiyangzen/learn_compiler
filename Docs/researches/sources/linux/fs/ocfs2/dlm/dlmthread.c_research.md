# Research: sources/linux/fs/ocfs2/dlm/dlmthread.c

## Purpose

`dlmthread.c` implements the main OCFS2 DLM background thread that purges unused lock resources, shuffles master lock queues, grants compatible blocked/converting locks, and flushes AST/BAST callbacks. It is the normal-progress engine that turns dirty lock-resource state changes from lock, convert, unlock, migration, and recovery code into visible grants and blocking notifications.

## Important APIs/Data Structures

- Thread lifecycle: `dlm_launch_thread()`, `dlm_complete_thread()`, and static `dlm_thread()` manage `dlm->dlm_thread_task`.
- Dirty/purge APIs: `dlm_kick_thread()`, `__dlm_dirty_lockres()`, `dlm_lockres_calc_usage()`, `__dlm_lockres_calc_usage()`, `__dlm_lockres_unused()`, `dlm_run_purge_list()`, `dlm_purge_lockres()`, and `__dlm_do_purge_lockres()`.
- Queue engine: `dlm_shuffle_lists()` inspects `res->granted`, `res->converting`, and `res->blocked`, moves grantable locks, updates `ml.type`/`ml.convert_type`, and queues ASTs or BASTs.
- Callback flushing: `dlm_flush_asts()` drains `dlm->pending_asts` and `dlm->pending_basts`, invoking local callbacks or sending proxy messages for remote locks.
- State/wait helpers: `__dlm_wait_on_lockres_flags()` sleeps until selected `res->state` flags clear; `dlm_dirty_list_empty()` is the wait predicate for the thread.

## Control Flow

Callers mark a master-owned lock resource dirty through `__dlm_dirty_lockres()` or `dlm_kick_thread(dlm, res)`. Dirty resources are placed on `dlm->dirty_list` and the DLM thread wait queue is woken. Independently, `__dlm_lockres_calc_usage()` may move unused lock resources to `dlm->purge_list` with a purge timestamp.

`dlm_thread()` loops until `kthread_should_stop()`. Each pass first calls `dlm_run_purge_list()`, using immediate purge during shutdown and timed purge otherwise. It then pulls up to `DLM_THREAD_MAX_DIRTY` resources from `dirty_list`, drops the global DLM lock before expensive queue work, and handles only resources mastered by the local node.

For an in-progress, recovering, or recovery-waiting lock resource, the thread clears the dirty flag temporarily and requeues the resource at the tail, delaying grant decisions until the transient state clears. For a stable master resource, `dlm_shuffle_lists()` checks converting locks first, then blocked locks. It grants the first compatible conversion/request, queues an AST, queues BASTs for incompatible holders, and loops back because one grant can unlock more work.

After dirty processing, `dlm_flush_asts()` delivers pending ASTs and BASTs. Local locks call local callback helpers; remote locks use proxy AST/BAST message helpers. The thread then sleeps on `dlm_thread_wq` until the dirty list becomes nonempty, the timeout expires, or shutdown is requested.

## Dependencies

- Kernel primitives: kthreads, wait queues, spinlocks, list APIs, jiffies, timed waits, and scheduler yield helpers.
- DLM common definitions: `struct dlm_ctxt`, `struct dlm_lock_resource`, `struct dlm_lock`, lock modes, owner constants, state bits, lock cookies, and reference helpers from `dlmcommon.h`.
- Cross-file DLM helpers: AST/BAST queuing and delivery, remote proxy callbacks, lock compatibility, dereference/drop-ref messaging, lockres hashing/unhashing, and shutdown state.
- Cluster headers are included because the DLM context and related code are cluster-aware, though this file primarily performs local queue maintenance.

## Integration Points

- Lock, convert, unlock, migration, and recovery code call `dlm_kick_thread()` or `__dlm_dirty_lockres()` whenever queue state may allow new grants.
- Recovery uses this file after finalization to rescan lock resources whose ownership or dead-node locks changed.
- Unlock code waits for BAST flushes through `dlm->ast_wq` before invoking some unlock AST callbacks.
- Purge logic integrates with lockres reference management and remote master refmap cleanup, including `dlm_drop_lockres_ref()` and `DLM_DEREF_RESPONSE_INPROG`.

## Risks

- Queue shuffling must preserve DLM compatibility semantics. A missed BAST can leave incompatible holders unaware, while an early AST can grant an unsafe lock.
- The code depends on precise lock ordering among `dlm->spinlock`, `res->spinlock`, and `dlm->ast_lock`; changing call sites can introduce deadlocks.
- Purge requires lock resources to be truly unused, not dirty, not recovering, with no inflight locks and an empty refmap. Incorrect usage accounting can unhash a live resource or leak an unused one.
- Dirty-list throttling and requeueing are deliberately lossy in timing but not in state; bugs around `DLM_LOCK_RES_DIRTY` can make grants lag indefinitely.
- The source contains duplicated declarations/logging text in the shown file body, which is a build-quality signal to verify in any compile of this snapshot.

## Test/Build Signals

- Build coverage should compile the OCFS2 DLM objects with `CONFIG_OCFS2_FS` enabled and warnings treated seriously, because this file is sensitive to duplicate declarations and missing helper prototypes.
- Runtime tests should exercise PR/EX compatibility, converting queue priority over blocked queue, BAST delivery to incompatible holders, unlock-triggered grants, and delayed dirty resources during recovery/migration.
- Purge tests should cover local-master and remote-master unused resources, shutdown-time purge, dereference-in-progress handling, and resource reuse while on the purge list.
- Lockdep and stress tests are especially useful because most correctness depends on spinlock ordering, wakeups, and reference lifetimes rather than isolated return values.

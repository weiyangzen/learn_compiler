# Research: sources/linux/block/blk-ioc.c

## Purpose
`blk-ioc.c` manages `io_context` objects, which carry per-task block I/O state such as I/O priority and per-queue elevator contexts (`io_cq`). It handles allocation, reference counting, fork/exit behavior, and the queue-to-task association cache used on the I/O issue path.

## Important APIs And Data Structures
- `struct io_context`: refcounted per-task object with `ioprio`, active refcount, and when `CONFIG_BLK_ICQ` is enabled, lock, radix tree, icq list, and delayed release work.
- `struct io_cq`: per-queue/per-task association used by I/O schedulers.
- Core APIs: `put_io_context()`, `exit_io_context()`, `set_task_ioprio()`, `__copy_io()`.
- ICQ APIs under `CONFIG_BLK_ICQ`: `ioc_clear_queue()`, `ioc_lookup_icq()`, `ioc_find_get_icq()`.
- Internal helpers: `alloc_io_context()`, `get_io_context()`, `ioc_create_icq()`, `ioc_destroy_icq()`, `ioc_release_fn()`, `ioc_delay_free()`.

## Control Flow
Tasks get an `io_context` lazily. `set_task_ioprio()` allocates one if needed after permission and LSM checks, then stores the new priority. `__copy_io()` either shares the parent context under `CLONE_IO` by bumping `active_ref`, or allocates a fresh context carrying only inherited I/O priority.

Exit runs through `exit_io_context()`, which detaches the task from its context and, when the last active user exits, tears down all scheduler associations before dropping the final reference. `put_io_context()` decrements the normal refcount; if outstanding `io_cq` objects still exist, `ioc_delay_free()` schedules `ioc_release_fn()` on a workqueue to perform reverse lock-order destruction safely.

With ICQ enabled, the hot path uses `ioc_lookup_icq()` under RCU to find a cached or radix-tree-mapped queue association. `ioc_find_get_icq()` ensures the current task has an `io_context`, takes a reference, and creates a new `io_cq` via `ioc_create_icq()` if necessary. Queue teardown uses `ioc_clear_queue()` to walk `q->icq_list` and destroy all associations.

## Dependencies
- Scheduler/elevator interfaces in `blk-mq-sched.h`.
- Task credentials and LSM hooks for ioprio updates.
- Radix tree, RCU, workqueue, and spinlock primitives.

## Integration Points
- Block I/O schedulers store per-task/per-queue state in `io_cq` objects initialized and destroyed through this file’s hooks.
- Task lifecycle code calls `__copy_io()` and `exit_io_context()`.
- Queue teardown paths call `ioc_clear_queue()` so an elevator can be removed safely.

## Risks
- Lock ordering across `ioc->lock` and `q->queue_lock` is subtle; the delayed-free work exists specifically to avoid deadlocks, so changes here are high-risk.
- The hot-path RCU lookup assumes current task and queue lifetime guarantees from callers.
- Reference counting uses both `refcount` and `active_ref`; confusing them can leak contexts or free shared contexts too early.

## Test/Build Signals
- Build signals: `CONFIG_BLK_ICQ` heavily changes behavior, so both enabled and disabled builds matter.
- Runtime signals: lookup failures can print a legacy `cfq: icq link failed!` error, and use-after-free issues here usually show as hard-to-reproduce scheduler crashes.
- Good tests include task fork/exit with and without `CLONE_IO`, queue teardown under load, concurrent I/O priority updates, and ICQ allocation failure handling.

# Research: sources/linux/fs/btrfs/async-thread.c

## Purpose
This file implements Btrfs-specific asynchronous workqueues. It wraps kernel workqueues with filesystem ownership, optional ordered completion callbacks, congestion tracking, and adaptive concurrency thresholding.

## Important APIs/Data Structures
- `struct btrfs_workqueue` owns the kernel `normal_wq`, Btrfs `fs_info`, ordered work list, locks, pending count, active limits, and threshold state.
- Public APIs include `btrfs_alloc_workqueue()`, `btrfs_alloc_ordered_workqueue()`, `btrfs_init_work()`, `btrfs_queue_work()`, `btrfs_destroy_workqueue()`, `btrfs_workqueue_set_max()`, `btrfs_workqueue_normal_congested()`, `btrfs_work_owner()`, `btrfs_workqueue_owner()`, and `btrfs_flush_workqueue()`.
- Internal state bits are `WORK_DONE_BIT` and `WORK_ORDER_DONE_BIT`.

## Control Flow
Allocation initializes Btrfs wrapper state and creates either a normal workqueue with adaptive `max_active` or an ordered workqueue with fixed concurrency of one. Thresholded queues start with low concurrency and grow/shrink based on pending work in `thresh_exec_hook()`.

`btrfs_queue_work()` attaches the target queue to the work item, increments pending threshold state, appends ordered work to `ordered_list` when needed, emits a trace event, and queues the underlying `work_struct`. `btrfs_work_helper()` runs in worker context, adjusts threshold state, calls the primary work function, and either traces completion immediately or marks `WORK_DONE_BIT` and invokes `run_ordered_work()`.

`run_ordered_work()` walks the ordered list from the head, runs ordered callbacks only after prior work is done, uses memory barriers to make primary-work updates visible to ordered callbacks, removes completed entries, and defers freeing the currently executing work item until it is safe.

## Dependencies
The implementation depends on Linux workqueues, lists, spinlocks, atomics, bitops, freezer-aware worker infrastructure through workqueue flags, Btrfs tracepoints, and Btrfs filesystem info ownership.

## Integration Points
The API is declared in `async-thread.h` and `async-thread.o` is part of core `btrfs-y`. Other Btrfs subsystems use it to queue filesystem work while preserving ordered completion where required. Tracepoints provide observability for allocation, queueing, scheduling, ordered scheduling, completion, and destruction.

## Risks
- Ordered callback lifetime is subtle: work may be freed by callbacks, so the helper avoids dereferencing after completion points.
- Memory ordering between primary work and ordered callbacks depends on `smp_mb__before_atomic()` paired with `smp_rmb()`.
- Threshold adjustment skips support for `NO_THRESHOLD` congestion and changes `max_active` only from worker context.
- `btrfs_workqueue_set_max()` changes only `limit_active`, not the current kernel workqueue max immediately.

## Test/Build Signals
Signals include successful Btrfs builds, queue/destroy/flush tests, ordered-work tests verifying callback order under parallel execution, tracepoint coverage, concurrency threshold behavior under load, and lifetime tests where work items free themselves in callbacks.

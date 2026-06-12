# Research: sources/linux/drivers/md/dm-vdo/funnel-workqueue.c

## Purpose
`funnel-workqueue.c` implements VDO work queues backed by funnel queues and kernel threads. It supports single-thread queues and round-robin multi-thread queues while presenting one common `struct vdo_work_queue` interface to completion producers.

## Important APIs/Data Structures
- `struct vdo_work_queue` is the common public handle with queue name, owner, type, and round-robin mode.
- `struct simple_work_queue` owns priority funnel queues, private thread context, wait state, idle flag, task pointer, and startup completion.
- `struct round_robin_work_queue` owns an array of simple service queues.
- Public APIs include `vdo_make_work_queue()`, `vdo_enqueue_work_queue()`, `vdo_finish_work_queue()`, `vdo_free_work_queue()`, `vdo_dump_work_queue()`, `vdo_dump_completion_to_buffer()`, `vdo_get_work_queue_private_data()`, `vdo_get_current_work_queue()`, `vdo_get_work_queue_owner()`, and `vdo_work_queue_type_is()`.

## Control Flow
Creation builds either one simple queue or a round-robin wrapper with multiple simple queues, starts kernel worker threads, and waits until each thread reaches VDO code. Producers enqueue completions by priority, then wake the worker only when the idle handoff says a wakeup is likely needed. Workers poll priority queues from highest to lowest, wait when no completion is visible, process completions with `vdo_run_completion()`, and stop after `kthread_stop()` once pending work is drained by normal polling. Round-robin enqueue uses a per-CPU rotor to select a subordinate queue.

## Dependencies
The file depends on Linux atomics, cache alignment, completions, kthreads, percpu state, wait queues, and scheduler helpers. Local dependencies include funnel queues, logging, allocation, numeric/assert helpers, string helpers, VDO completion definitions, and status codes.

## Integration Points
VDO completion submission flows through `vdo_enqueue_work_queue()`. Thread-local helper APIs allow code running inside a VDO worker to find its queue, owner, and private context. Queue types can provide start/finish hooks and priority defaults through `struct vdo_work_queue_type`.

## Risks
- Priority selection is best effort; a race can let a lower-priority completion run before a newly enqueued high-priority completion.
- Lost-wakeup prevention depends on paired memory barriers around the `idle` flag and funnel queue polling.
- The implementation assumes queue shutdown is not racing with new enqueue operations.
- Round-robin distribution is approximate and per-CPU rotor reuse can produce unevenness under light or pinned workloads.

## Test/Build Signals
Useful tests include queue startup/teardown, completion execution on worker threads, priority behavior, idle wakeup races, kthread stop with pending completions, round-robin distribution, and current-queue/private-data helpers. Build signals include valid `TASK_COMM_LEN` thread names and successful linkage to VDO completion routines.

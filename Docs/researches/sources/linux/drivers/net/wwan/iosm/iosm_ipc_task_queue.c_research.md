# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_task_queue.c

## Purpose
Implements a small serialized tasklet queue for IOSM IMEM work that must be deferred from interrupt or callback context. It accepts callback tasks, optionally copies a message payload, schedules a tasklet, and can synchronously wait for the callback result.

## Important APIs/Data Structures
Public APIs are `ipc_task_queue_send_task`, `ipc_task_init`, and `ipc_task_deinit`. Internally it uses `struct ipc_task_queue`, `struct ipc_task_queue_args`, `struct ipc_task`, a fixed-size circular queue of `IPC_THREAD_QUEUE_SIZE`, a spinlock, and per-call `struct completion` objects for synchronous calls.

## Control Flow
`ipc_task_queue_send_task` duplicates the message when `size > 0`, then calls `ipc_task_queue_add_task`. Queue insertion takes `q_lock`, checks that advancing `q_wpos` would not equal `q_rpos`, stores the callback tuple, issues `smp_wmb`, updates `q_wpos`, and schedules the tasklet. The tasklet handler walks from `q_rpos` to `q_wpos`, invokes each callback if non-null, stores `response`, completes synchronous waiters, frees copied messages, clears the queue slot, and advances `q_rpos`. Deinit kills the tasklet, frees it, and completes/frees outstanding queue entries without invoking callbacks.

## Dependencies
Depends on Linux tasklets, spinlocks, completions, `kmemdup`, atomic GFP allocation, and IOSM `struct iosm_imem`. Logging uses the device stored in `ipc_task`.

## Integration Points
Used by IOSM IMEM and interrupt paths that need a common serialized execution context. Callback signature standardizes delivery of `ipc_imem`, an integer argument, optional message data, and size. Synchronous callers receive the task callback return code through the queue slot after completion.

## Risks
The synchronous wait stores a completion on the caller stack; correctness depends on the task slot not being reused before the waiter reads `response`. Queue slot cleanup in the tasklet intentionally avoids locking, relying on ring timing assumptions. Full queues drop work with `-EIO`. Tasklets run in softirq context, so callbacks cannot sleep. `ipc_task_deinit` frees the tasklet pointer before cleanup of queued entries, which is fine for killed tasklets but makes lifecycle ordering important.

## Test/Build Signals
Builds with IOSM driver support. Useful tests include async and sync task submission, queue-full behavior, copied payload freeing, deinit with pending synchronous callers, and callbacks submitted from IRQ context. Runtime errors include "queue is full" and "add task failed" logs.

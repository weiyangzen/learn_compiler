# Research: sources/linux/drivers/md/dm-vdo/completion.c

## Purpose

This file implements the common VDO completion scheduler. A completion carries the next callback, error handler, target thread, result code, and queue state for asynchronous multi-threaded operations across VDO zones.

## Important APIs/Data Structures

- `vdo_initialize_completion()` zeroes and initializes a `struct vdo_completion` with its owner `struct vdo` and completion type.
- `vdo_set_completion_result()` records the first non-success result without masking an older error.
- `vdo_launch_completion_with_priority()` either runs the completion immediately on the current thread or enqueues it on the target VDO work queue.
- `vdo_finish_completion()` marks a completion complete and relaunches it if a callback exists.
- `vdo_enqueue_completion()` validates the target thread and pushes work to `vdo->threads[thread_id].queue`.
- `vdo_requeue_completion_if_needed()` is a guard helper for callbacks that must regain execution on a specific thread before touching state.

## Control Flow

- Callers prepare a completion with callback, error handler, target callback thread, and parent context.
- Launch checks `completion->requeue` and compares `callback_thread_id` with `vdo_get_callback_thread_id()`. If already on the right thread and not forced to requeue, it calls `vdo_run_completion()`; otherwise it enqueues work.
- When a completion runs, `vdo_run_completion()` dispatches to the error handler if `result != VDO_SUCCESS` and an error handler is present; otherwise it runs the normal callback.
- Finishing sets `complete = true`, then uses the same launch path to notify any registered callback.
- Requeueing clears `requeue`, stores queue priority, resets `my_queue`, and submits to the selected work queue.

## Dependencies

- Depends on `completion.h` for inline dispatch helpers and declarations.
- Uses `logger.h`, `permassert.h`, `status-codes.h`, `types.h`, `vio.h`, and `vdo.h`.
- Relies on VDO work queues and thread configuration exposed by `struct vdo`, including `thread_config.thread_count` and `threads[thread_id].queue`.

## Integration Points

- Almost every asynchronous VDO subsystem uses this file: data-vio processing, block-map page fetches, metadata VIOs, pool release batching, journal callbacks, and admin drain/resume operations.
- `continue_vio_after_io()` and related VIO helpers feed I/O completions back into this callback model.
- Zone-specific helpers in `data-vio.h` and `block-map.c` set `callback_thread_id` before launching to preserve single-threaded zone ownership.

## Risks

- `complete` is only a programming-error detector, not a cross-thread synchronization primitive. Treating it as observable operation state would be unsafe.
- Failing to set the correct callback thread can run callbacks against the wrong zone and corrupt lock-free data structures.
- Long same-thread callback chains can overflow the stack unless callers set `requeue` or use helpers that force requeue.
- `vdo_set_completion_result()` intentionally preserves the first error; later code must not assume a success result can overwrite an earlier failure.

## Test/Build Signals

- Build signal: all users must agree on `struct vdo_completion` fields from `types.h` and queue priorities from VDO thread definitions.
- Runtime signal: assertions in `vdo_enqueue_completion()` catch invalid thread IDs before queueing.
- Behavioral signal: callbacks should run inline when already on the target thread, enqueue when crossing zones, and honor error-handler dispatch when `result` is non-success.
- Failure signal: BUG on invalid thread IDs, repeated finish of a completed completion, or stale `requeue` behavior points to lifecycle misuse by a caller.

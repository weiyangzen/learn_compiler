# Research: sources/linux/io_uring/loop.c

## Purpose
This file implements optional loop-mode execution for an io_uring context. A context-provided `loop_step` callback drives repeated work while the helper coordinates CQ waiting, task_work execution, local work, signal interruption, and CQ overflow flushing.

## Important APIs/Data Structures
The exported API is `io_run_loop()`. Internal helpers include `io_loop_nr_cqes()`, `io_loop_wait_start()`, `io_loop_wait_finish()`, `io_loop_wait()`, and `__io_run_loop()`. The main data structure is `iou_loop_params`, especially `cq_wait_idx`, which identifies the CQ tail index the loop wants to wait for.

## Control Flow
`io_run_loop()` first ensures task-work execution is allowed, locks `ctx->uring_lock`, and calls `__io_run_loop()`. Each iteration calls `ctx->loop_step(ctx, &lp)`. Continue results may sleep until CQ progress, then run pending task_work, check signals, execute local io_uring work, and flush CQ overflow when needed. Stop exits with success; invalid callback results fail with `-EINVAL`.

## Dependencies
The file depends on `io_uring.h` for context locking and overflow helpers, `wait.h` for task-work/local-work operations, and `loop.h` for the loop contract.

## Integration Points
`io_uring_enter()` diverts to `io_run_loop()` when `io_has_loop_ops(ctx)` is true, so loop-mode bypasses the normal submit/wait logic for that enter call. Completion and overflow behavior still uses core io_uring helpers.

## Risks
The callback is trusted to maintain meaningful `iou_loop_params`. A missing callback returns `-EFAULT`; unexpected return codes are rejected. Sleep/wake correctness depends on `ctx->cq_wait_nr`, CQ tail reads, `check_cq`, and local work checks being ordered under the ring lock.

## Test/Build Signals
Signals include `io_uring_enter()` returning loop callback errors, signal interruption as `-EINTR`, observable CQ wait/wake behavior, task_work progress while looping, and CQ overflow recovery during loop execution.

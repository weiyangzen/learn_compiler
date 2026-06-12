# Research: sources/linux/io_uring/loop.h

## Purpose
This header declares the small internal interface for io_uring loop-mode contexts.

## Important APIs/Data Structures
`struct iou_loop_params` contains `cq_wait_idx`, the CQ index hint used by `loop.c` for sleeping until completions advance. The enum defines `IOU_LOOP_CONTINUE` and `IOU_LOOP_STOP`. `io_has_loop_ops()` checks whether `ctx->loop_step` is installed, and `io_run_loop()` is the exported executor.

## Control Flow
The core enter path calls `io_has_loop_ops()` and, when true, hands control to `io_run_loop()`. The loop callback returns continue or stop status and may update `cq_wait_idx` to affect sleep behavior.

## Dependencies
The header depends on `linux/io_uring_types.h` for `io_ring_ctx` and is used by `io_uring.c` and `loop.c`.

## Integration Points
It integrates an optional callback-driven execution mode into the syscall path without changing the normal opcode dispatch API.

## Risks
Because `io_has_loop_ops()` uses `data_race(ctx->loop_step)`, users must treat the callback pointer as concurrently visible state. New loop users must obey the locking expectations of `io_run_loop()`.

## Test/Build Signals
Build signals are limited to contexts that populate `loop_step`. Runtime signals are `io_uring_enter()` taking the loop path, callback return validation, and CQ wait behavior keyed by `cq_wait_idx`.

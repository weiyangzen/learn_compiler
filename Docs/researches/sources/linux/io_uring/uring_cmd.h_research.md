# Research: sources/linux/io_uring/uring_cmd.h

## Purpose
Declares io_uring command passthrough state and helpers used by command dispatch, cleanup, cancellation, polling, and multishot completion.

## Important APIs/Data Structures
`struct io_async_cmd` contains an `iou_vec` scratch vector and storage for two SQEs. Declared APIs cover command prep/issue/SQE copy/cleanup, cancellation, multishot CQE32 posting, cache freeing, and multishot poll arming.

## Control Flow
Command prep/issue may allocate async command state; cleanup returns that state to cache; cancellation calls into driver command handling; polling and multishot helpers are used by driver-facing command flows.

## Dependencies
Includes public `linux/io_uring/cmd.h` and io_uring types. Depends on `struct io_uring_cqe`, `__poll_t`, and request/context types.

## Integration Points
Used by `uring_cmd.c`, `rw.c` IOPOLL handling, and operation dispatch.

## Risks
The embedded two-SQE storage must match command code expectations for SQE128 or copied command data. Prototype changes affect driver-facing passthrough behavior.

## Test/Build Signals
Build signal is successful passthrough command compilation. Runtime signals include command issue, cleanup, cancellation, polling, and multishot command completions.

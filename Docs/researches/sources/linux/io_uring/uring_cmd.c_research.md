# Research: sources/linux/io_uring/uring_cmd.c

## Purpose
Implements passthrough `uring_cmd` support for file operations, including SQE preparation/copying, driver command issue, cancellation, fixed-buffer import helpers, blocking issue handoff, command polling, multishot CQEs, and buffer selection.

## Important APIs/Data Structures
Uses `struct io_uring_cmd` from public command headers and `struct io_async_cmd` from `uring_cmd.h`. Public APIs include `io_uring_cmd_prep`, `io_uring_cmd`, `io_uring_cmd_sqe_copy`, `io_uring_cmd_cleanup`, `io_uring_try_cancel_uring_cmd`, `io_uring_cmd_import_fixed`, `io_uring_cmd_import_fixed_vec`, `io_uring_cmd_issue_blocking`, `io_cmd_poll_multishot`, `io_uring_cmd_post_mshot_cqe32`, `io_uring_cmd_buffer_select`, `io_uring_mshot_cmd_post_cqe`, and `io_cmd_cache_free`.

## Control Flow
Prep validates command support and flags, stores command metadata, and may copy SQEs into async command storage. Issue calls the file's `uring_cmd` operation with issue flags, handles deferred/blocking command paths, and tracks cancelable commands in the ring hash list. Completion helpers post normal, CQE32, or multishot CQEs. Fixed import helpers convert registered buffers to iterators for drivers.

## Dependencies
Depends on file `f_op->uring_cmd`/`uring_cmd_iopoll`, security hooks, registered resources, allocation caches, kbuf buffer selection, and poll support.

## Integration Points
Device/file drivers implement the command callbacks. `rw.c` IOPOLL can poll uring_cmd requests. Cancellation walks `ctx->cancelable_uring_cmd`. Buffer selection and fixed-buffer import integrate command passthrough with io_uring registered/provided buffers.

## Risks
Driver-facing lifetime and cancellation rules are subtle. SQE copying must preserve command data for async execution. Multishot CQE posting must stop on overflow/cancel. Fixed-buffer import must enforce registered-buffer range and direction constraints.

## Test/Build Signals
Build validates command API and driver callback signatures. Runtime signals require passthrough command tests from supporting drivers, cancellation, iopoll command completion, fixed-buffer import, blocking issue, and multishot command CQEs.

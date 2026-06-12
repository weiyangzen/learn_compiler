# Research: sources/linux/io_uring/rw.h

## Purpose
Declares io_uring read/write request state and operation entry points shared by dispatch, poll, task-work, and resource code.

## Important APIs/Data Structures
`struct io_meta_state` saves metadata iterator state. `struct io_async_rw` contains an `iou_vec`, accumulated `bytes_done`, active/restorable `iov_iter`, fast iovec, buffer group, and a union of buffered wait-page queue or direct-I/O metadata. The header declares prep/issue functions for all read/write variants, cleanup, failure, task completion, multishot read, and async cache freeing.

## Control Flow
Request prep allocates/fills `io_async_rw`; issue functions consume it; completion and cleanup functions release vector memory and selected buffers. The union layout determines whether buffered retry or direct-I/O metadata can be active.

## Dependencies
Includes io_uring types and `linux/pagemap.h` for `wait_page_queue`. It relies on `struct iou_vec`, `io_tw_req`, and `io_tw_token_t` from core io_uring types.

## Integration Points
Used by `rw.c`, `tw.c` for indirect task_work completion, and operation definition tables. Resource import APIs populate the `iou_vec` stored here.

## Risks
The `struct_group(clear, ...)` layout is likely used for selective reset elsewhere, so field movement can affect cleanup assumptions. The wait-page/metadata union enforces mutually exclusive modes; violating that causes data corruption.

## Test/Build Signals
Build validates function prototypes and struct availability. Runtime coverage should include cleanup after vectored/fixed I/O, multishot read completion, and direct metadata requests.

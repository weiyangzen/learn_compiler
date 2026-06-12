# Research: sources/linux/io_uring/msg_ring.h

## Purpose
This header declares the internal API for io_uring message-ring operations.

## Important APIs/Data Structures
The exposed functions are `io_uring_sync_msg_ring()`, `io_msg_ring_prep()`, `io_msg_ring()`, and `io_msg_ring_cleanup()`. The command payload itself is private to `msg_ring.c`.

## Control Flow
`opdef.c` calls the prep and issue hooks for `IORING_OP_MSG_RING`; core cleanup calls `io_msg_ring_cleanup()` when a request grabbed a source file. Synchronous users can call `io_uring_sync_msg_ring()` to send a data message directly from an SQE.

## Dependencies
The declarations require `io_kiocb` and `io_uring_sqe` types from io_uring core/UAPI headers.

## Integration Points
It bridges `opdef.c`, core request cleanup, and any synchronous message-ring caller to the implementation in `msg_ring.c`.

## Risks
The header is intentionally narrow; incorrect cleanup registration in `opdef.c` would leak source file refs for SEND_FD messages.

## Test/Build Signals
Build signals include successful linkage of `IORING_OP_MSG_RING`. Runtime signals are prep/issue behavior, sync data-message delivery, and cleanup invocation on failed or canceled SEND_FD requests.

# Research: sources/linux/io_uring/cancel.h

## Purpose
`cancel.h` defines shared cancellation criteria and helper prototypes for io_uring cancellation backends.

## Important APIs/Data Structures
`struct io_cancel_data` contains ring context, user data, file pointer, opcode, flags, and cancel sequence. It declares async/sync cancel APIs, request match helpers, hlist remove helpers, generic teardown cancellation, and `io_cancel_ctx_cb()`. Inline `io_cancel_match_sequence()` marks requests with a sequence to avoid repeated matches.

## Control Flow
Most control flow is implemented in `cancel.c`. The inline sequence helper returns true if a request was already seen for the current sequence; otherwise it records the sequence and returns false.

## Dependencies
It depends on `linux/io_uring_types.h` and backend users that provide `struct io_wq_work`, `struct io_ring_ctx`, and request lists.

## Integration Points
Poll, waitid, futex, timeout, uring-cmd, io-wq, and ring lifecycle code include this header to share cancellation matching semantics.

## Risks
Misusing `io_cancel_match_sequence()` can either double-cancel or skip valid requests. All callers must respect locking requirements for hlist traversal and ring state.

## Test/Build Signals
Successful cross-subsystem builds validate prototypes. Runtime cancellation tests validate the shared matching semantics.

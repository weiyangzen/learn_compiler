# Research: sources/linux/io_uring/refs.h

## Purpose
Provides inline reference-count helpers for `struct io_kiocb` requests that temporarily need atomic lifetime management across callbacks, poll wakeups, linked timeouts, or task_work.

## Important APIs/Data Structures
`req_ref_zero_or_close_to_overflow` detects invalid zero or near-overflow states. Helpers include `req_ref_inc_not_zero`, `req_ref_put_and_test_atomic`, `req_ref_put_and_test`, `req_ref_get`, `req_ref_put`, `__io_req_set_refcount`, and `io_req_set_refcount`. They operate on `req->refs` and `REQ_F_REFCOUNT`.

## Control Flow
Callers opt into refcounting through `io_req_set_refcount` or `__io_req_set_refcount`. Subsequent get/put helpers assert the request is refcounted and warn on suspicious counts. `req_ref_put_and_test` treats non-refcounted requests as immediately releasable.

## Dependencies
Includes `linux/atomic.h` and `linux/io_uring_types.h`. Used by timeout and poll-related code that needs request lifetime protection.

## Integration Points
Linked timeout code increments a previous request reference before canceling it asynchronously. Generic request free paths use put-and-test helpers to decide when to queue linked work and free the request.

## Risks
Incorrectly setting or skipping `REQ_F_REFCOUNT` can lead to premature free, leaked requests, or overflow warnings. Atomic and non-atomic put helpers must be chosen based on whether concurrent references are possible.

## Test/Build Signals
Build signal is inline compatibility with all request users. Runtime signals are absence of refcount WARNs in poll, timeout, cancellation, and linked request stress tests.

# Research: sources/linux/io_uring/futex.c

## Purpose
`futex.c` implements io_uring futex wait, waitv, wake, cancellation, and per-ring futex wait data caching.

## Important APIs/Data Structures
`struct io_futex` holds user address, value, mask, flags, wait count, and waitv unqueue state. `struct io_futex_data` wraps a single `futex_q`; `struct io_futexv_data` owns a flexible array of `futex_vector` entries and an ownership bit. Public APIs include futex prep/issue functions, cancel/remove helpers, and cache init/free.

## Control Flow
Prep validates SQE fields, converts futex2 flags, validates values/masks, and marks wait requests inflight. Single wait issue allocates cached wait data, initializes `futex_q`, calls `futex_wait_setup()`, and adds the request to `ctx->futex_list` if armed. Waitv parses vectors at prep, then issue calls `futex_wait_multiple_setup()` and either arms all waiters or completes through wake-side ownership. Wake calls `futex_wake()`. Cancellation unqueues armed futexes or claims waitv ownership, sets `-ECANCELED`, and queues task work completion.

## Dependencies
The file depends on kernel futex internals, io_uring task work, request async data, hlist cancellation helpers from `cancel.c`, and allocation cache helpers.

## Integration Points
Cancel paths in `cancel.c` call `io_futex_cancel()` and `io_futex_remove_all()`. Ring setup/teardown initializes/frees the futex cache through `futex.h`. CQ completion runs through io task work callbacks.

## Risks
Wake/cancel races are delicate: waitv uses an atomic ownership bit, and single wait relies on `futex_unqueue()` success. Request async data must be freed or returned to cache exactly once. Wait setup temporarily changes task state and must restore runnable state for async io_uring.

## Test/Build Signals
Compiled with `CONFIG_FUTEX`. Runtime tests should cover wait success, wake counts, waitv index results, invalid masks/flags, cancellation races, and ring teardown with armed futex waits.

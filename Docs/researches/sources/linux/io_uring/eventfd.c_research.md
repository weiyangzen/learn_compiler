# Research: sources/linux/io_uring/eventfd.c

## Purpose
`eventfd.c` implements eventfd registration, unregistration, and signaling for io_uring completion notifications.

## Important APIs/Data Structures
`struct io_ev_fd` stores the eventfd context, async-only mode, last observed CQ tail, refcount, pending ops bits, and RCU head. Public functions are `io_eventfd_register()`, `io_eventfd_unregister()`, and `io_eventfd_signal()`.

## Control Flow
Registration copies an fd from userspace, obtains an `eventfd_ctx`, snapshots the current CQ tail, initializes refcount and flags, and RCU-publishes the pointer. Signaling RCU-loads rings and eventfd state, honors disabled CQ flags and async-only mode, suppresses duplicate notifications when no new CQE was posted, and signals directly or via an RCU callback if signaling is not currently allowed. Unregistration clears the ring flag, RCU-removes the pointer, and drops the reference.

## Dependencies
The implementation depends on eventfd, eventpoll wake masks, RCU, io-wq worker detection, completion locking, and io_uring ring state.

## Integration Points
Registration ioctls call register/unregister while holding `uring_lock`. CQE posting paths call `io_eventfd_signal()` to notify userspace waiters.

## Risks
Lifetime is RCU/refcount managed, so missed references can race unregister with signal. Duplicate suppression relies on `ctx->cached_cq_tail` under `completion_lock`. Deferred signaling uses an atomic bit to avoid queuing multiple callbacks.

## Test/Build Signals
Runtime tests should cover normal eventfd notification, disabled notifications, async-only notification from worker context, unregister races, and no-signal behavior when CQ tail has not advanced.

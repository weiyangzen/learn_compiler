# Research: sources/linux/rust/kernel/sync/condvar.rs

## Purpose
This file wraps the kernel `struct wait_queue_head` as a Rust `CondVar`. It gives Rust kernel code a condition-variable style primitive that can atomically release a lock guard, sleep, and reacquire the lock on wakeup.

## Important APIs/data structures
The `new_condvar!` macro creates a pinned initializer with an optional name and a static lock class. `CondVar` stores an `Opaque<bindings::wait_queue_head>` and is pinned because the underlying wait queue contains self-referential list state. `CondVarTimeoutResult` represents timeout, wake, and signal outcomes for timed interruptible waits.

## Control flow
Construction calls `bindings::__init_waitqueue_head`. All waits route through `wait_internal`: allocate and initialize a `wait_queue_entry`, prepare exclusive waiting, call `Guard::do_unlocked` around `schedule_timeout`, then finish the wait and return remaining jiffies. Public wait variants choose task state and timeout, then optionally query `current!().signal_pending()`. Notification calls `__wake_up` or `__wake_up_sync`.

## Dependencies
The file depends on the generic lock `Backend` and `Guard`, task sleep-state constants, `MAX_SCHEDULE_TIMEOUT`, `Jiffies`, `Opaque`, `LockClassKey`, and pin-init support. It relies on Linux wait queue, scheduler, and wakeup bindings.

## Integration points
`CondVar` integrates with any `Guard<T, B>` from the generic lock layer, so it works with mutexes, spinlocks where sleeping rules allow, and other lock backends. `PollCondVar` in `sync/poll.rs` reuses the wait queue head for poll registration.

## Risks
Callers must loop on the protected predicate because wakeups are not sticky and may be spurious. Interruptible APIs require checking return values. The freezable wait comments warn that holding locks across freezing can deadlock. Incorrect use in atomic context or with an unsuitable lock backend can violate kernel sleep rules even if the Rust type checks.

## Test/build signals
Examples document mutex plus condvar usage. Build coverage requires generated bindings for wait queues, wakeups, and scheduler functions, plus lockdep symbols for class-key initialization.

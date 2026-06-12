# Research: sources/linux/rust/kernel/sync/poll.rs

## Purpose
This file connects Rust condition variables to Linux polling infrastructure. It wraps `struct poll_table` and provides `PollCondVar`, a condition variable whose wait queue can be safely registered with `poll_wait`.

## Important APIs/data structures
`PollTable<'a>` is a transparent wrapper around a nullable `*mut bindings::poll_table` with a lifetime marker. `PollCondVar` contains a pinned `CondVar`. `new_poll_condvar!` creates a pinned initializer with a static lock class.

## Control flow
`PollTable::from_raw` constructs the wrapper from a C pointer under the invariant that it is null or valid. `register_wait` passes the file pointer, the condvar wait queue head, and the poll table to `bindings::poll_wait`. `PollCondVar` delegates CondVar methods through `Deref`. Its pinned drop first calls `__wake_up_pollfree` and then waits for `synchronize_rcu`.

## Dependencies
The file depends on `fs::File`, `CondVar`, `LockClassKey`, pin-init and pinned-drop macros, C string helpers, and RCU synchronization bindings.

## Integration points
Poll implementations can accept a `PollTable` from VFS-style callbacks, register a file with a `PollCondVar`, and later wake poll waiters using inherited `CondVar` notification methods.

## Risks
The lifetime and drop logic are critical. Epoll may retain wait queue references after registration, so `PollCondVar` must remain pinned and must execute the pollfree/RCU grace-period sequence before memory is invalidated. Misusing `from_raw` with an invalid poll table pointer would violate the wrapper invariant.

## Test/build signals
Build requires poll, wait queue, and RCU bindings. Runtime validation should include poll registration followed by drop to exercise `__wake_up_pollfree` and `synchronize_rcu`, and notification behavior through the dereferenced condvar.

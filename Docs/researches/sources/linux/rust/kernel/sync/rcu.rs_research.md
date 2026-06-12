# Research: sources/linux/rust/kernel/sync/rcu.rs

## Purpose
This file provides a minimal Rust guard for RCU read-side critical sections. It expresses “RCU read lock held on this thread/CPU” as a non-`Send` RAII value.

## Important APIs/data structures
`Guard(NotThreadSafe)` is the evidence type. `Guard::new` acquires `rcu_read_lock`, `unlock(self)` explicitly consumes the guard, and `Drop` releases via `rcu_read_unlock`. `read_lock()` is a convenience constructor.

## Control flow
Creating a guard calls the C RCU read-lock binding and stores the non-thread-safe marker. Dropping the guard calls the matching unlock binding. `Default` delegates to `new`, and `unlock(self)` relies on normal drop at the end of the method.

## Dependencies
The file depends only on generated RCU bindings and `types::NotThreadSafe`.

## Integration points
Other wrappers can require an `rcu::Guard` value when exposing APIs that need RCU protection. `PollCondVar` uses `synchronize_rcu` directly rather than this guard because it needs a grace period, not a read-side critical section.

## Risks
The guard is intentionally not `Send`; moving it across threads or CPU contexts would invalidate the evidence. The type does not encode all kernel RCU variants, nesting policies, or sleep constraints beyond the basic lock/unlock pair.

## Test/build signals
Build signals are the presence of `rcu_read_lock` and `rcu_read_unlock` bindings. Behavioral checks should verify RAII unlock on scope exit and explicit `unlock(self)` consumption.

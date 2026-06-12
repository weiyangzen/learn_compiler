# Research: sources/linux/rust/kernel/sync/lock.rs

## Purpose
This file defines the generic Rust lock abstraction used by mutexes, spinlocks, and global locks. It separates common ownership, guard, pinning, and protected-data behavior from backend-specific kernel locking operations.

## Important APIs/data structures
`Backend` is the unsafe trait implemented by concrete lock types. It defines `State`, `GuardState`, initialization, lock, try-lock, unlock, relock, and lockdep assertion hooks. `Lock<T, B>` stores opaque backend state and `UnsafeCell<T>` protected data. `Guard<'a, T, B>` owns the lock state until drop and provides `Deref`, `DerefMut` for `Unpin`, and pinned mutable access via `as_mut`.

## Control flow
`Lock::new` initializes protected data and backend state with a lock class. `lock()` calls `B::lock`, then constructs a `Guard` after `B::assert_is_held`. `try_lock()` mirrors this with optional guard construction. Dropping a guard calls `B::unlock`. `Guard::do_unlocked` temporarily unlocks, installs a `ScopeGuard` to relock, runs a callback, and then restores ownership even if the callback returns early.

## Dependencies
The file depends on `LockClassKey`, `Opaque`, `ScopeGuard`, `NotThreadSafe`, `UnsafeCell`, pin-init wrappers, and backend modules `mutex`, `spinlock`, and `global`.

## Integration points
`CondVar` uses `Guard::do_unlocked` to sleep without holding a lock. Backend aliases in `mutex.rs` and `spinlock.rs` expose `Lock<T, B>` as public primitives. `Lock<(), B>::from_raw` allows wrapping externally initialized C lock state.

## Risks
The safety of the entire abstraction depends on backend implementations enforcing exclusive access and matching `relock` semantics to the original acquisition path. `Guard` is deliberately not `Send`; moving it across task contexts would break ownership assumptions. `from_raw` relies on `repr(C)` layout and only works for zero-sized protected data.

## Test/build signals
Doctests show guard-to-lock identity checks and pinned mutable access. Build signals include successful expansion of pin-init wrappers and backend lockdep assertions for each concrete backend.

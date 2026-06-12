# Research: sources/linux/rust/kernel/sync/lock/global.rs

## Purpose
This file supports statically allocated global locks. It gives Rust modules a way to define `static` mutexes or spinlocks with explicit one-time initialization and optional globally associated data protected by that lock.

## Important APIs/data structures
`GlobalLockBackend` is a marker trait carrying the lock name, protected item type, backend type, and lock class. `GlobalLock<B>` wraps `Lock<B::Item, B::Backend>`. `GlobalGuard<B>` wraps a `'static` guard. `GlobalLockedBy<T, B>` mirrors `LockedBy` for values protected by a unique global lock. The `global_lock!` macro defines the marker type, backend implementation, and static lock.

## Control flow
`GlobalLock::new` creates an uninitialized backend state in a `const` context and stores the initial data. `init()` initializes the backend lock once using `B::NAME` and `B::get_lock_class()`. `lock()` and `try_lock()` delegate to the inner `Lock`. `GlobalLockedBy` grants immutable or mutable access only when passed the corresponding `GlobalGuard`.

## Dependencies
The file depends on the generic lock layer, `MutexBackend`, `SpinLockBackend`, `LockedBy`, `LockClassKey`, `Opaque`, `CStr`, `UnsafeCell`, and pinning primitives.

## Integration points
The macro is exported as `kernel::sync::global_lock!`, and `lock.rs` re-exports `GlobalLock`, `GlobalGuard`, `GlobalLockBackend`, and `GlobalLockedBy`. Module initializers are expected to call `init()` before any lock use.

## Risks
`GlobalLock::new` is unsafe because callers must initialize before use and must not reuse the marker type for another lock. Calling `init()` more than once can corrupt backend lock state. The uniqueness argument for `GlobalLockedBy` depends on the generated marker type being used for exactly one static lock.

## Test/build signals
The examples cover a global counter and per-instance fields protected by one global mutex. Build coverage should exercise macro expansion for both `Mutex` and `SpinLock` backends and verify required lock-class symbols are available.

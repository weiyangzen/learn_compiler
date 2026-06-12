# Research: sources/linux/rust/kernel/sync/lock/spinlock.rs

## Purpose
This file exposes kernel `spinlock_t` as a Rust `SpinLock<T>` using the generic lock framework. It is intended for short critical sections where sleeping is not allowed.

## Important APIs/data structures
`new_spinlock!` creates a pinned initializer with an optional lock name and static lock class. `SpinLock<T>` aliases `Lock<T, SpinLockBackend>`, and `SpinLockGuard<'a, T>` aliases the matching `Guard`. `SpinLockBackend` uses `bindings::spinlock_t` and unit guard state.

## Control flow
Initialization calls `__spin_lock_init`. Lock acquisition calls `spin_lock`; release calls `spin_unlock`. `try_lock()` calls `spin_trylock` and returns `Some(())` on nonzero success. Lockdep verification calls `spin_assert_is_held`.

## Dependencies
The file depends on `sync/lock.rs`, generated spinlock bindings, and lock-class infrastructure.

## Integration points
`SpinLock` is re-exported through the sync module and is supported by `global_lock_inner!` for global statics. It can protect data through the same `Guard` API as `Mutex`, including `Deref`/`DerefMut` and pinned access.

## Risks
The abstraction does not itself enforce “no sleep while held”; callers must respect kernel spinlock context rules. Long critical sections or calling blocking APIs while holding the guard can harm latency or deadlock. Backend safety relies on C spinlock semantics and correct lock initialization.

## Test/build signals
Examples exercise initialization and mutation through a spinlock guard. Build signals are successful linkage to `__spin_lock_init`, `spin_lock`, `spin_unlock`, `spin_trylock`, and `spin_assert_is_held`.

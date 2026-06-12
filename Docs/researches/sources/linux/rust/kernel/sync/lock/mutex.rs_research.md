# Research: sources/linux/rust/kernel/sync/lock/mutex.rs

## Purpose
This file exposes the Linux kernel `struct mutex` through the generic `Lock` abstraction. It provides a sleeping mutual exclusion primitive for Rust kernel code.

## Important APIs/data structures
`new_mutex!` creates a pinned mutex initializer with an optional name and static lock class. `Mutex<T>` is `Lock<T, MutexBackend>`, and `MutexGuard<'a, T>` is the corresponding generic `Guard`. `MutexBackend` implements `Backend` over `bindings::mutex` with unit guard state.

## Control flow
Initialization delegates to `bindings::__mutex_init`. `lock()` uses `bindings::mutex_lock`; `try_lock()` calls `mutex_trylock` and maps a nonzero result to `Some(())`; `unlock()` calls `mutex_unlock`; `assert_is_held()` uses `mutex_assert_is_held`.

## Dependencies
The file depends on `sync/lock.rs` for the generic lock and guard behavior, plus Linux mutex and lockdep bindings.

## Integration points
`Mutex` is the common protected-data lock used in examples for `CondVar`, `LockedBy`, and other modules. `global_lock_inner!` maps global `Mutex<T>` declarations to `MutexBackend`.

## Risks
Kernel mutexes may sleep, so callers must not use them from atomic or IRQ contexts. Safety depends on the C mutex implementation enforcing mutual exclusion and on `Lock::new` or global initialization having been called before use.

## Test/build signals
Doctests exercise pinned initialization and interior mutability through shared `&Mutex<T>`. Binding availability for `__mutex_init`, `mutex_lock`, `mutex_unlock`, `mutex_trylock`, and `mutex_assert_is_held` is the primary build signal.

# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_mutex.h

## Purpose
This header defines the sanitizer runtime's lock primitives: a simple spin mutex, a semaphore abstraction, an optional deadlock-checked lock base, a compact reader-writer mutex, and scoped lock guards. It is designed for allocator/runtime use where the standard library may be unavailable or undesirable.

## Important APIs/data structures
- `StaticSpinMutex`: one-byte atomic lock with `Init`, `Lock`, `TryLock`, `Unlock`, `CheckLocked`.
- `SpinMutex`: constructor-initialized wrapper around `StaticSpinMutex`.
- `Semaphore`: destruction-safe token counter with `Wait` and `Post`.
- `MutexType` enum values and conventions: `MutexInvalid`, `MutexThreadRegistry`, `MutexLastCommon`, `MutexUnchecked`, `MutexLeaf`, `MutexMulti`.
- `MutexMeta`: lock-order metadata used when deadlock checking is enabled.
- `CheckedMutex`: optional typed-lock tracking layer.
- `Mutex`: reader-writer mutex built from a 64-bit atomic state plus writer/reader semaphores.
- RAII helpers: `GenericScopedLock`, `GenericScopedReadLock`, `GenericScopedRWLock`, plus typedefs `SpinMutexLock`, `Lock`, `ReadLock`, `RWLock`.

## Control flow
- `StaticSpinMutex` tries a single atomic exchange fast path, then falls back to `LockSlow()` in the `.cpp`.
- `Mutex` uses one packed 64-bit state word with:
  - reader count,
  - waiting reader count,
  - waiting writer count,
  - writer-held flag,
  - spin-wait flags for one active writer and one active reader.
- `Lock` and `ReadLock` both prefer active spinning for a bounded number of iterations, then increment the corresponding waiter count and sleep via `Semaphore`.
- Unlock paths decide whether to wake one writer or a batch of readers based on current state and the spin-wait flags, reducing thundering-herd wakeups.
- `CheckedMutex` injects deadlock tracking calls only when `SANITIZER_CHECK_DEADLOCKS` is enabled, otherwise it compiles away.

## Dependencies
- Internal atomics, libc helpers, and thread-safety annotations from:
  - `sanitizer_atomic.h`
  - `sanitizer_internal_defs.h`
  - `sanitizer_libc.h`
  - `sanitizer_thread_safety.h`
- Platform implementations of `FutexWait` and `FutexWake`.

## Integration points
- Used broadly inside sanitizer allocators, thread registries, logging, crash reporting, and platform backends.
- Tool runtimes can assign semantic `MutexType` values to participate in deadlock checking.
- The scoped-lock typedefs are the idiomatic API consumed by the rest of sanitizer_common.

## Risks
- The packed-state RW mutex is compact and fast but nontrivial; maintenance errors in bit layout or wakeup policy would be subtle.
- `CheckWriteLocked` intentionally does not verify thread ownership, only that some thread owns the write lock. That is a deliberate compromise for stop-the-world scenarios.
- Deadlock checking availability differs by platform and build mode, so behavior is not uniform across targets.

## Test/build signals
- Thread-safety annotations provide static-analysis hooks in compatible builds.
- The header's logic is assertion-heavy (`CHECK`, `DCHECK`) in lock-state validations.
- Successful concurrent use by allocator and registry code is the de facto runtime test, especially around reader/writer fairness and wakeup correctness.

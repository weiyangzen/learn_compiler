# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_mutex.cpp

## Purpose
This file implements the non-inline behavior behind sanitizer mutex primitives: slow spinning for `StaticSpinMutex`, futex-backed `Semaphore` parking/unparking, and optional runtime deadlock checking for typed mutexes in debug-capable builds.

## Important APIs/data structures
- `StaticSpinMutex::LockSlow`
- `Semaphore::Wait`, `Semaphore::Post`
- Deadlock-debugging globals under `SANITIZER_CHECK_DEADLOCKS`:
  - `mutex_meta`
  - `mutex_can_lock`
  - `mutex_multi`
  - `mutex_meta_mtx`
  - `mutex_type_count`
- `DebugMutexInit`
- `InternalDeadlockDetector` with per-thread `locked[]`, sequence numbers, and recursion counts
- `CheckedMutex::{LockImpl, UnlockImpl, CheckNoLocksImpl}`

## Control flow
- `StaticSpinMutex::LockSlow` spins with `proc_yield(1)` for the first 100 iterations, then falls back to `internal_sched_yield`, retrying an atomic exchange until the lock is acquired.
- `Semaphore::Wait` polls the atomic ticket count, blocks with `FutexWait` when zero, and decrements the count with acquire semantics when a token is available.
- `Semaphore::Post` increments the token count and wakes waiting threads with `FutexWake`.
- Deadlock checking initializes lazily:
  - `DebugMutexInit` reads the weak `mutex_meta` table, builds an adjacency matrix of allowed lock nesting, expands `MutexLeaf` semantics, computes transitive closure, and rejects cycles.
  - `InternalDeadlockDetector::Lock` finds the most recently acquired mutex type and verifies that the new type is allowed under it, with special handling for `MutexMulti`.
  - `Unlock` decrements recursion or clears the recorded lock state.
  - `CheckNoLocks` verifies the current thread holds none of the tracked mutex types.

## Dependencies
- Inline types and constants from `sanitizer_mutex.h`.
- Generic runtime helpers from `sanitizer_common.h`, including `Printf`, `Die`, `proc_yield`, and `SanitizerToolName`.
- Futex/scheduling hooks implemented by platform backends.

## Integration points
- Every sanitizer component using `StaticSpinMutex`, `Semaphore`, or typed `Mutex` ultimately depends on these implementations.
- Tool-specific runtimes can override the weak `mutex_meta` table and `PrintMutexPC` to define and diagnose a lock hierarchy.
- The TLS deadlock detector state is intentionally used by the `__tls_get_addr` interceptor, which is why the TLS model is forced to `initial-exec`.

## Risks
- Deadlock detection is disabled on Apple, Go, and some early-init environments because thread-local support is not uniformly safe there; behavior differs significantly by target.
- The lock-hierarchy checker works on mutex types, not instances. That is efficient but can miss some instance-specific cycles by design.
- Wrong `mutex_meta` tables can either spuriously fail at startup or fail to catch real inversions.

## Test/build signals
- Build-time gating through `SANITIZER_CHECK_DEADLOCKS` determines whether debug checking code exists.
- Runtime `CHECK`s are the main verification mechanism for hierarchy validity and lock-state correctness.
- Successful operation of higher-level runtime locks and absence of deadlock-checker crashes in debug builds are the practical validation signals.

# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_mutex.cpp

## Purpose
`sanitizer_mutex.cpp` implements slow paths for sanitizer runtime synchronization primitives and optional debug deadlock detection. It complements the mostly inline reader-writer mutex and RAII lock definitions in `sanitizer_mutex.h`.

## Important APIs/Data Structures
- `StaticSpinMutex::LockSlow` spins with `proc_yield` and then `internal_sched_yield` until the lock state becomes available.
- `Semaphore::Wait` and `Semaphore::Post` implement a counting semaphore over `atomic_uint32_t` plus platform `FutexWait`/`FutexWake`.
- Under `SANITIZER_CHECK_DEADLOCKS`, weak `mutex_meta` and `PrintMutexPC` let tools define lock hierarchy metadata.
- `InternalDeadlockDetector` is thread-local and records locked mutex types, acquisition sequence, PCs, and recursion counts.
- `DebugMutexInit` builds the lock-order adjacency matrix, applies leaf/multi markers, computes transitive closure, and rejects cycles.

## Control Flow
The spin-mutex slow path yields cheaply for the first 100 iterations and then yields through the platform scheduler. Semaphore wait loops until the count is nonzero, sleeping through `FutexWait` while the value is zero; post increments the count and wakes waiters. Debug deadlock detection initializes lazily per thread on first checked lock, guarded by a static spin mutex for metadata setup. Each checked lock compares the new mutex type against the most recently acquired type and fails if the hierarchy does not permit the order; unlock clears or decrements recursion.

## Dependencies
The file depends on `sanitizer_mutex.h`, `sanitizer_common.h`, atomics, platform `FutexWait`/`FutexWake`, `internal_sched_yield`, `proc_yield`, `THREADLOCAL`, and reporting helpers.

## Integration Points
All sanitizer runtimes using `Mutex`, `SpinMutex`, `Semaphore`, `Lock`, `ReadLock`, or `RWLock` rely on this file for contended behavior. Debug builds can override weak mutex metadata to enforce tool-specific lock ordering and catch runtime-internal deadlocks.

## Risks
Semaphore correctness relies on platform futex implementations matching the atomic state contract. Deadlock detection is type-based rather than instance-based, so it intentionally misses some instance cycles and requires accurate metadata from tools. The detector is initial-exec TLS because it may be touched by `__tls_get_addr` interceptors; changing TLS model can cause startup crashes.

## Test/Build Signals
Tests should exercise contended spin locks, semaphore wait/post with multiple waiters, reader/writer mutex wake ordering through the header implementation, and debug deadlock metadata with valid order, invalid order, leaf locks, multi locks, recursion, and cycle detection. Build signals include debug and release sanitizer runtimes on platforms with different futex backends.

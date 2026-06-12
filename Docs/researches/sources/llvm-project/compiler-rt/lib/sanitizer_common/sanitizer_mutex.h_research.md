# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_mutex.h

## Purpose
`sanitizer_mutex.h` defines the sanitizer runtime synchronization primitives: spin mutexes, semaphores, a compact reader-writer mutex, optional checked-lock metadata, and RAII lock wrappers. The implementation avoids C++ standard library synchronization and is suitable for early runtime code.

## Important APIs/Data Structures
- `StaticSpinMutex` is a zero-initializable spin lock with `Init`, `Lock`, `TryLock`, `Unlock`, and `CheckLocked`.
- `SpinMutex` adds constructor initialization for normal objects.
- `Semaphore` is a destruction-safe counting semaphore with `Wait` and `Post`.
- `MutexType`, `MutexMeta`, and `CheckedMutex` support optional deadlock checking in debug builds.
- `Mutex` is a reader-writer mutex backed by a single `atomic_uint64_t` state, two `Semaphore`s, and bitfields for reader count, waiting readers, waiting writers, writer lock, and spin-wait flags.
- `GenericScopedLock`, `GenericScopedReadLock`, and `GenericScopedRWLock` provide RAII wrappers, with aliases `SpinMutexLock`, `Lock`, `ReadLock`, and `RWLock`.

## Control Flow
`Mutex::Lock` attempts to set the writer bit when no readers or writer hold the mutex. If locked, it spins briefly, marks writer spin-wait state, and eventually increments waiting-writer count and blocks. `Unlock` clears writer ownership and wakes either one writer or all waiting readers depending on state. `ReadLock` increments reader count when no writer holds the lock; otherwise it spins, marks reader spin-wait state, or blocks as a waiting reader. `ReadUnlock` decrements reader count and wakes one waiting writer when the last reader leaves.

## Dependencies
The header depends on sanitizer atomics, internal definitions, libc wrappers, and thread-safety annotation macros. The blocking paths depend on `FutexWait` and `FutexWake` definitions supplied by platform files.

## Integration Points
These locks are used throughout sanitizer_common, allocator runtimes, thread registries, reports, symbolizers, and platform code. The Clang thread-safety annotations make lock usage visible to static analysis. Tools can assign mutex types beyond `MutexLastCommon` and provide hierarchy metadata in debug builds.

## Risks
The packed state bitfield gives each counter 20 bits; overflow would corrupt lock state under extreme waiter/reader counts. Reader preference while readers are present can delay writers. Correctness depends on memory-order choices and futex wake protocols. The checked-lock system is disabled for Apple early initialization and Go, so debug coverage differs by platform.

## Test/Build Signals
Tests should cover uncontended and contended write locks, read sharing, writer wake after readers exit, reader wake after writer exit, try-lock failure, RAII wrapper behavior, `CheckLocked`/`CheckReadLocked`, and deadlock checking when enabled. ThreadSanitizer/AddressSanitizer runtime stress tests are important because these locks guard core runtime state.

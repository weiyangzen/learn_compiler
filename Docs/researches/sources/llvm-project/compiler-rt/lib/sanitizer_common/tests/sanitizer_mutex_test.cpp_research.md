# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_mutex_test.cpp

## Purpose
This file stress-tests sanitizer mutex primitives and semaphore behavior under multi-threaded access.

## Important APIs/Data Structures
`TestData<MutexType>` guards a cache-line-padded array and uses `GenericScopedLock`, `GenericScopedReadLock`, `SpinMutex`, `Mutex`, and `Semaphore`. APIs include `Init`, `Lock`, `TryLock`, `Unlock`, `CheckLocked`, `CheckReadLocked`, `Post`, and `Wait`.

## Control Flow
Worker threads repeatedly perform locked writes, try-lock writes, or mixed read/write operations while checking invariant equality across the array. The semaphore test validates posted counts and a blocking worker awakened by `Post`.

## Dependencies
It depends on `sanitizer_mutex.h`, sanitizer common helpers, portable pthread wrappers, GoogleTest, and string headers.

## Integration Points
These primitives protect shared sanitizer runtime structures such as allocators, registries, and reports.

## Risks
The test is timing- and scheduler-sensitive because it uses many iterations and a one-second sleep to observe semaphore blocking. It checks correctness under contention but not fairness.

## Test/Build Signals
Passing indicates spin mutexes, reader/writer mutexes, try-lock paths, lock-check assertions, and semaphore wait/post semantics survive concurrent use.

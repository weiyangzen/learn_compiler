# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/mutex_posix.cpp

## Purpose
This file implements `gwp_asan::Mutex` operations using POSIX pthread mutexes.

## Important APIs/Data Structures
It implements `Mutex::lock`, `Mutex::tryLock`, and `Mutex::unlock` over the inherited `pthread_mutex_t Mu`.

## Control Flow
`lock()` and `unlock()` assert that pthread calls succeed, while `tryLock()` returns whether `pthread_mutex_trylock()` acquired the mutex.

## Dependencies
It depends on `gwp_asan/mutex.h`, `<pthread.h>`, and `<assert.h>`.

## Integration Points
The allocator's pool and backtrace mutexes use this implementation on POSIX platforms.

## Risks
Asserts disappear in non-debug builds, so unexpected pthread errors would be ignored after assignment to `(void)Status`. The mutex is non-recursive, matching allocator assumptions but requiring careful signal/fork handling.

## Test/Build Signals
`tests/mutex_test.cpp` is the direct signal; allocator concurrency and enable/disable tests exercise it indirectly.

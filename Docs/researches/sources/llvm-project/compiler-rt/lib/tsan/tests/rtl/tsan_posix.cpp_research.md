# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_posix.cpp

## Purpose
This file tests POSIX-specific TSan behavior for pthread thread-specific destructors, thread-local accesses, and condition variables.

## Important APIs/data structures
It defines `thread_key`, `CondContext`, thread entry functions, and uses `pthread_key_t`, `pthread_cond_t`, `pthread_mutex_t`, `pthread_create`, `pthread_join`, and TSan memory access APIs through helpers.

## Control flow
The destructor test creates TLS keys whose destructors chain through multiple keys and validates destructor execution. The thread-local test accesses `__thread` storage from a spawned thread. The condition-variable test synchronizes a worker and main thread using pthread mutex/cond operations.

## Dependencies
It depends on POSIX pthreads, `tsan_interface.h`, `tsan_posix_util.h`, `tsan_test_util.h`, and gtest.

## Integration points
These tests validate POSIX interceptors, thread lifecycle handling, TLS recognition, and condition-variable synchronization integration.

## Risks
Thread-specific destructor ordering and iteration behavior are platform-sensitive. TLS range detection must be correct to avoid false report locations. Condition-variable tests can be timing-sensitive if synchronization is broken.

## Test/build signals
Passing POSIX RTL tests indicates pthread interceptors and TSan thread/TLS integration work on the host platform.

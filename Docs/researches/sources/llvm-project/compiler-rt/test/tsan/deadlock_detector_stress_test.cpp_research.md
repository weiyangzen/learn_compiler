# Research: sources/llvm-project/compiler-rt/test/tsan/deadlock_detector_stress_test.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `deadlock_detector_stress_test.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `PthreadMutex`, `supports_read_lock`, `supports_recursive_lock`, `lock`, `unlock`, `try_lock`, `rdlock`, `rdunlock`, `try_rdlock`, `PthreadRecursiveMutex`, `PthreadSpinLock`, `PthreadRWLock`, `LockTest`, `Init`, `... (61 more)`.
- Shared/static state includes `static int test_number = -1`, `static int iter_count = 100000`, `pthread_mutexattr_t attr`, `pthread_mutex_t mu_`, `pthread_spinlock_t mu_`, `pthread_rwlock_t mu_`.
- Important runtime APIs exercised: `pthread_create`, `pthread_join`, `pthread_mutex_destroy`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `pthread_rwlock_rdlock`, `pthread_rwlock_wrlock`, `read`.

## Control Flow
Key execution symbols are `PthreadMutex`, `supports_read_lock`, `supports_recursive_lock`, `lock`, `unlock`, `try_lock`, `rdlock`, `rdunlock`, `try_rdlock`, `PthreadRecursiveMutex`, `... (65 more)`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `assert.h`, `new`
- POSIX pthread runtime
- lit RUN pipeline: %clangxx_tsan %s -o %t -DLockType=PthreadMutex; %deflake %run %t | FileCheck %s --check-prefix=CHECK --check-prefix=CHECK-NOT-SECOND; ...

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.
- Deadlock detector expectations depend on deterministic lock-order construction and may be noisy if the test races with teardown.

## Test/Build Signals
- Directive summary: CHECK=44, CHECK-NEXT=5, CHECK-NOT=10, CHECK-NOT-SECOND=1, CHECK-NOT-SECOND-NOT=2, CHECK-RD=8, CHECK-RD-NOT=2, CHECK-REC=2, CHECK-SECOND=8, CHECK-SECOND-NEXT=2, RUN=9.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `lock-order-inversion`, `DONE`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.

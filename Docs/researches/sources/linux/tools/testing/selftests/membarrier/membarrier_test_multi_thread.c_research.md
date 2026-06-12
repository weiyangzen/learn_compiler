# Research: sources/linux/tools/testing/selftests/membarrier/membarrier_test_multi_thread.c

## Purpose
This program runs the shared membarrier test suite while the process has an additional live pthread. It checks membarrier command behavior in a multi-threaded process.

## Important APIs/Data Structures
It uses a `pthread_t`, a mutex, a condition variable, and two globals: `thread_ready` and `thread_quit`. It includes `membarrier_test_impl.h` for all syscall test functions.

## Control Flow
The worker thread signals readiness, then waits on a condition variable until told to quit. `test_mt_membarrier()` starts the thread, waits for readiness, runs shared failure and success membarrier tests, signals quit, and joins. `main()` sets a kselftest plan of 16, validates query support, runs the multi-threaded test, and exits pass.

## Dependencies
It depends on pthreads, the membarrier syscall, kernel UAPI headers, and kselftest helpers.

## Integration Points
This file is built by the membarrier Makefile and reuses the same static implementation as the single-thread binary, providing coverage of process-private expedited barriers when more than one thread exists.

## Risks
The unused local `int i;` in `test_mt_membarrier()` is harmless but noisy. If the worker thread fails to start or signal readiness, the test can hang because pthread return values are not checked.

## Test/Build Signals
A passing run reports the planned membarrier subtests and exits pass. Skips come from shared query validation. Failures usually indicate changed errno behavior, registration bugs, or unsupported commands being advertised incorrectly.

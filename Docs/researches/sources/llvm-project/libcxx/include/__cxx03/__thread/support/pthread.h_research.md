# Research: sources/llvm-project/libcxx/include/__cxx03/__thread/support/pthread.h

## Purpose
Implements the libc++ internal thread support API on POSIX pthreads.

## Important APIs/Data Structures
Aliases pthread types to internal mutex, recursive mutex, condvar, once, thread, thread-id, TLS, and timespec types. Defines inline wrappers for mutex lifecycle and locking, condition variables including timed waits, once, thread create/join/detach/current-id/compare/yield/sleep, and TLS key operations.

## Control Flow
Wrappers call `pthread_mutex_*`, `pthread_cond_*`, `pthread_once`, `pthread_create`, `pthread_join`, `pthread_detach`, `pthread_self`, `pthread_equal`, `sched_yield`, sleep helpers, and `pthread_key_*`. Timed operations convert chrono durations to absolute or relative `timespec` values through libc++ chrono support.

## Dependencies
Includes chrono-to-timespec helpers, chrono duration, `ctime`, `<errno.h>`, `<pthread.h>`, and `<sched.h>`.

## Integration Points
This is the default Unix-like backend selected by `support.h` and underlies most libc++ standard threading primitives on POSIX systems.

## Risks
Pthread id representation differs on some platforms, with conditional handling for platforms where `pthread_t` is not directly an integer. Timed wait clock semantics, recursive mutex initialization, and error-code normalization are common portability risks.

## Test/Build Signals
Run the standard libc++ thread, mutex, recursive mutex, condition variable, timed wait, once, TLS, sleep, yield, and thread-id tests on representative POSIX platforms. Build tests should cover platform branches for pthread id representation.

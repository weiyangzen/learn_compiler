# Research: sources/linux/tools/testing/selftests/futex/functional/futex_requeue_pi.c

## Purpose
Exercises priority-inheritance futex requeue operations used by PI-aware condition variable and mutex implementations.

## Important APIs/Data Structures
Uses `atomic_t` counters, futexes `f1`, `f2`, `wake_complete`, `struct thread_arg`, fixture variants for timeout/broadcast/owner/locked cases, and RT thread creation helpers.

## Control Flow
For each variant, starts waiters on `FUTEX_WAIT_REQUEUE_PI`, optionally starts a third-party PI owner, starts a signal or broadcast requeue waker, joins all threads, and reports failures from waiters, waker, or blocker.

## Dependencies
Requires pthreads, realtime scheduling privileges, PI futex support, and kselftest harness.

## Integration Points
Central PI requeue functional test in the futex suite.

## Risks
Scheduling policy setup may fail without privileges. Timing and waiter-count loops are sensitive to thread scheduling and timeout variants.

## Test/Build Signals
Harness prints variant arguments and reports fail when any thread records a futex or timeout error.

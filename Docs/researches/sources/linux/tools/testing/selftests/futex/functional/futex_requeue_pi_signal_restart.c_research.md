# Research: sources/linux/tools/testing/selftests/futex/functional/futex_requeue_pi_signal_restart.c

## Purpose
Tests signal handling around `futex_wait_requeue_pi()` before and after requeue.

## Important APIs/Data Structures
Uses futexes `f1` and `f2`, atomic `requeued`, SIGUSR1 handler, realtime thread creation, and futex PI lock/requeue/unlock wrappers.

## Control Flow
Installs signal handler, starts waiter in `FUTEX_WAIT_REQUEUE_PI`, locks PI futex in main, repeatedly signals before requeue until requeue succeeds, marks requeued, signals again, expects waiter to return with `EWOULDBLOCK`, then unlocks.

## Dependencies
Requires pthreads, signals, realtime scheduling, and PI futex support.

## Integration Points
Functional regression test for signal restart semantics in PI requeue.

## Risks
Loop depends on signal/requeue race timing. Scheduler privileges are needed for the explicit SCHED_FIFO attributes.

## Test/Build Signals
Harness failure occurs on unexpected waiter return, failed requeue, or PI futex lock/unlock errors.

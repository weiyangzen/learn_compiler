# Research: sources/linux/tools/testing/selftests/futex/functional/futex_requeue.c

## Purpose
Tests non-PI `FUTEX_CMP_REQUEUE` behavior for single and multiple waiters.

## Important APIs/Data Structures
Uses global `f1`, local `f2`, waiter threads, timeout constant, and futex wrappers `futex_wait`, `futex_cmp_requeue`, and `futex_wake`.

## Control Flow
Starts waiters on `f1`, sleeps briefly for blocking, requeues some or all waiters to `f2`, then wakes from `f2` and checks returned counts.

## Dependencies
Requires pthreads and standard futex syscall support.

## Integration Points
Part of functional futex runner and uses shared `futextest.h`.

## Risks
Relies on `usleep(WAKE_WAIT_US)` to let waiters block; slow scheduling can affect counts.

## Test/Build Signals
Kselftest expectations fail if requeue/wake counts differ from expected values.

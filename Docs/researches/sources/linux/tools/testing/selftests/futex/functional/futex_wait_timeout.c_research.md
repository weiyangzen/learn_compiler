# Research: sources/linux/tools/testing/selftests/futex/functional/futex_wait_timeout.c

## Purpose
Validates timeout behavior for several futex wait operations, including bitset, PI requeue, PI lock, and waitv.

## Important APIs/Data Structures
Uses `futex_wait`, `futex_wait_bitset`, `futex_wait_requeue_pi`, `futex_lock_pi`, `futex_waitv`, shared `futex_pi`, and timeout helpers.

## Control Flow
Computes relative or absolute timeouts, calls each futex operation, and checks expected `ETIMEDOUT` or `ENOSYS`. For PI lock, a helper thread holds the PI futex indefinitely.

## Dependencies
Requires pthreads, clock APIs, futex PI, futex waitv, and kselftest harness.

## Integration Points
Functional runner coverage for timeout semantics and clock selection.

## Risks
Very short default timeout can be sensitive to system timing. The helper thread intentionally blocks forever and is not joined.

## Test/Build Signals
Each subtest emits pass/fail for expected timeout errno and invalid clock flag behavior.

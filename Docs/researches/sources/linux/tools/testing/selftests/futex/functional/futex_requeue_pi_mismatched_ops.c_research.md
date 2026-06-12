# Research: sources/linux/tools/testing/selftests/futex/functional/futex_requeue_pi_mismatched_ops.c

## Purpose
Ensures the kernel rejects `FUTEX_CMP_REQUEUE_PI` when the waiter blocked with plain `FUTEX_WAIT`.

## Important APIs/Data Structures
Uses global `f1`, `f2`, `child_ret`, a blocking child thread, and futex wrappers for wait, cmp-requeue-PI, and wake.

## Control Flow
Starts a child waiting with `FUTEX_WAIT`, sleeps to let it block, attempts PI requeue, expects `EINVAL`, wakes the child normally, and joins.

## Dependencies
Requires pthreads and PI futex syscall support.

## Integration Points
Part of the futex functional runner, covering mismatch safety in requeue PI.

## Risks
Uses fixed one-second sleep for waiter readiness. The final else branch labels a failure as pass text, which may confuse result interpretation.

## Test/Build Signals
Pass requires `EINVAL` from mismatched PI requeue and successful wake of the child waiter.

# Research: sources/gcc/libgomp/config/posix/bar.h

## Purpose
Defines the default POSIX libgomp barrier structure and inline barrier-state helpers.

## Important APIs/Data Structures
- `gomp_barrier_t` stores mutexes, semaphores, `total`, `arrived`, `generation`, and `cancellable`.
- Flag constants match other libgomp barriers: `BAR_TASK_PENDING`, `BAR_WAS_LAST`, `BAR_WAITING_FOR_TASK`, `BAR_CANCELLED`, `BAR_INCR`.
- Inline helpers: `gomp_barrier_wait_start`, `gomp_barrier_wait_cancel_start`, `gomp_team_barrier_wait_final`, `gomp_barrier_last_thread`, `gomp_barrier_wait_last`, task-pending toggles, `gomp_team_barrier_done`, and completion tests.

## Control Flow
- `gomp_barrier_wait_start` locks `mutex1`, snapshots generation flags, increments `arrived`, and marks the last thread.
- `gomp_barrier_wait_cancel_start` additionally exits early if the barrier is already cancelled.
- `gomp_team_barrier_done` stores the next generation with release semantics to synchronize waiters that poll it.

## Dependencies
- Includes `<pthread.h>` and expects `gomp_mutex_t`/`gomp_sem_t` from other platform headers.

## Integration Points
- Used by `bar.c` and any POSIX simple barrier wrapper.
- The type and flag definitions are part of the default synchronization contract for generic libgomp code.

## Risks
- Generation packing and arrival counting must remain consistent with `bar.c`'s semaphore protocol.
- The explicit comment referencing PR112356 highlights that the release store in `gomp_team_barrier_done` is a bug fix, not an optional optimization.

## Test/Build Signals
- Build signal is correct interaction with whichever mutex/semaphore backend the target selected.
- Runtime barrier-generation and task tests validate the inline state transitions.

# Research: sources/gcc/libgomp/config/posix/bar.c

## Purpose
Implements the default POSIX barrier for libgomp using mutexes and semaphores instead of `pthread_barrier_t`, because libgomp needs dynamic barrier-count adjustment and task-aware wakeups.

## Important APIs/Data Structures
- Core routines: `gomp_barrier_init`, `gomp_barrier_destroy`, `gomp_barrier_reinit`, `gomp_barrier_wait`, `gomp_barrier_wait_end`.
- Team-aware routines: `gomp_team_barrier_wait_end`, `gomp_team_barrier_wait_cancel_end`, `gomp_team_barrier_wait_cancel`, `gomp_team_barrier_wake`, `gomp_team_barrier_cancel`.
- Uses `gomp_barrier_t` from `bar.h`, with `mutex1`, optional `mutex2`, `sem1`, `sem2`, arrival counters, generation, and `cancellable`.

## Control Flow
- Initialization sets up mutexes/semaphores and clears counters.
- Ordinary waits take `mutex1`, mark the last arriver via `bar.h`, and then either release all peers and wait for exit acknowledgment (`sem2`) or block on `sem1` until the generation advances.
- Team barrier variants additionally inspect `team->task_count`, dispatch `gomp_barrier_handle_tasks` when needed, and use the generation flags to manage `BAR_TASK_PENDING` and `BAR_CANCELLED`.
- `gomp_team_barrier_cancel` sets `BAR_CANCELLED`, wakes cancellable waiters, and waits for `sem2` handshake when necessary.
- `gomp_team_barrier_wake` posts to `sem1` a requested number of times, defaulting to all peers.

## Dependencies
- Includes `libgomp.h`.
- Uses `gomp_mutex_*`, `gomp_sem_*`, atomic builtins, `gomp_thread`, and task/team runtime helpers.

## Integration Points
- This is the default barrier implementation for POSIX-like targets and is wrapped by `simple-bar.h`.
- Central to team synchronization, task draining at barriers, and cancellation semantics in the generic runtime.

## Risks
- The two-semaphore protocol is correct but intricate; lost posts or incorrect arrival accounting would deadlock.
- Behavior changes depending on `HAVE_SYNC_BUILTINS`, which alters how decrement-after-wakeup is synchronized.
- Barrier cancellation is subtle because it coordinates both `barrier.mutex1` and `team->task_lock`.

## Test/Build Signals
- Build signal is successful compilation with either POSIX semaphores or the fallback implementation.
- Runtime signal is broad: OpenMP barrier, task, and cancellation tests all exercise this file.

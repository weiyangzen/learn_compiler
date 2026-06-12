# Research: sources/gcc/libgfortran/caf/shmem/counter_barrier.c

## Purpose
`counter_barrier.c` implements a synchronization primitive that doubles as both a reusable barrier and a waitable counter. The SHMEM runtime uses it for global team sync, active-image tracking, collective coordination, and queue-like event counts.

## Important APIs/data structures
- `counter_barrier_init`
- `counter_barrier_wait`
- `counter_barrier_add_locked`, `counter_barrier_add`
- `counter_barrier_init_add`
- `counter_barrier_get_count`
- Internal locking helpers around the embedded mutex

## Control flow
Barrier initialization sets both `wait_count` and `count` to the initial population and initializes the shared mutex/condition variable. `counter_barrier_wait` decrements `wait_count`, wakes peers when the group is complete, and then resets the barrier for the next wait group by toggling `curr_wait_group`. The add functions modify both the stable count and the current wait state, allowing the same primitive to track dynamic population changes such as failed or finished images.

## Dependencies
- `counter_barrier.h`
- `supervisor.h`, `thread_support.h`

## Integration points
Used by `sync.c`, `collective_subroutine.c`, `supervisor.c`, and team metadata. It is one of the most reused primitives in the SHMEM backend.

## Risks
- Reusability depends on the `curr_wait_group` toggle; mistakes here would cause spurious wakeups or stuck waiters.
- `counter_barrier_init_add` assumes the caller already holds the right lock/context.
- Dynamic count changes must remain consistent with the number of participating images.

## Test/build signals
- Multi-process barrier reuse and dynamic participant-count tests are the best validation.
- Failed-image paths in the supervisor exercise the count-adjustment logic indirectly.

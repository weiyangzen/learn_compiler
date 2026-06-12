# Research: sources/linux/include/drm/task_barrier.h

## Purpose
Implements a reusable two-phase task rendezvous barrier for a configurable number of cooperating kernel tasks.

## Important APIs/Data Structures
`struct task_barrier` stores task count, atomic arrival count, and enter/exit semaphores. Inline APIs include init, add/remove task, `task_barrier_enter`, `task_barrier_exit`, and `task_barrier_full`.

## Control Flow
Tasks increment the count at the entry phase; the last arrival opens the enter turnstile for all tasks. At exit, tasks decrement; the last exiting task opens the exit turnstile, allowing repeated barrier reuse.

## Dependencies
Depends on Linux semaphores and atomics.

## Integration Points
Integrates with DRM worker groups that need all tasks aligned before and after a critical region.

## Risks
The `n` task count is not internally locked, so add/remove must happen outside active barrier use. If fewer than `n` tasks arrive, waiters block indefinitely.

## Test/Build Signals
Build signals are inline compilation. Runtime signals include all participating tasks passing both phases and no semaphore leaks or deadlocks under repeated use.

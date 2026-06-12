# Research: sources/gcc/libgomp/config/linux/sem.h

## Purpose
Defines libgomp's Linux internal semaphore representation and fast-path operations.

## Important APIs/Data Structures
- `typedef int gomp_sem_t;`
- `SEM_WAIT` uses the sign bit as a waiter marker; `SEM_INC` is the unit step.
- Inline APIs: `gomp_sem_init`, `gomp_sem_destroy`, `gomp_sem_wait`, `gomp_sem_post`, `gomp_sem_getcount`.
- External slow paths: `gomp_sem_wait_slow`, `gomp_sem_post_slow`.

## Control Flow
- `gomp_sem_wait` loops while a positive count is visible, attempting atomic decrement; otherwise it enters `gomp_sem_wait_slow`.
- `gomp_sem_post` atomically increments and clears the wait flag; if a waiter had been marked, it calls the slow wake path.
- `gomp_sem_getcount` returns `-1` when waiters are flagged and otherwise converts the packed count back to a public value.

## Dependencies
- Uses GCC atomic builtins and libgomp memory-order macros.
- Requires `sem.c` for the contended paths.

## Integration Points
- Forms the semaphore substrate for Linux barriers and any internal signaling that must avoid pthread semaphore overhead.

## Risks
- The public-looking `getcount` deliberately reports `-1` on waiter presence rather than an exact count, so callers must not over-interpret it.
- Signed arithmetic over the waiter bit needs careful maintenance if the representation changes.

## Test/Build Signals
- Header compiles on Linux targets with atomic support.
- Runtime semaphore and barrier stress tests validate the packed-state protocol.

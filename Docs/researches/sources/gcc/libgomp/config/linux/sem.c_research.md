# Research: sources/gcc/libgomp/config/linux/sem.c

## Purpose
Implements Linux futex-backed slow paths for libgomp's internal counting semaphore.

## Important APIs/Data Structures
- `gomp_sem_wait_slow(gomp_sem_t *sem, int count)` handles contended waits.
- `gomp_sem_post_slow(gomp_sem_t *sem)` wakes one waiter.
- Semaphore state packs the count and a waiters flag into one `int`, using `SEM_WAIT` and `SEM_INC`.

## Control Flow
- `gomp_sem_wait_slow` initially spins while the count is zero; if unchanged, it CASes in `SEM_WAIT` and sleeps.
- If a post arrives during spinning, it decrements the count and returns.
- The second loop preserves the wait flag, consumes one permit when available, and may recursively post to wake additional waiters.
- `gomp_sem_post_slow` is a thin `futex_wake(sem, 1)` wrapper.

## Dependencies
- Includes `wait.h` for spin and futex helpers.
- Works with inline fast paths from `sem.h`.

## Integration Points
- Used by barriers and other internal synchronization code that needs a counting semaphore but wants a cheaper primitive than POSIX `sem_t`.

## Risks
- Count and wait-flag packing makes overflow and signed-bit handling subtle.
- Correct wake propagation depends on the special-case logic that re-wakes peers when multiple permits become available.

## Test/Build Signals
- Linux contended barrier tests exercise this code heavily.
- Successful handoff under repeated `post`/`wait` races is the relevant runtime signal.

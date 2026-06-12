# Research: sources/gcc/libgomp/config/posix/sem.c

## Purpose
Implements the default POSIX semaphore backend for libgomp, including a pthread condition-variable fallback when native POSIX semaphores are broken.

## Important APIs/Data Structures
- Fallback-mode functions: `gomp_sem_init`, `gomp_sem_wait`, `gomp_sem_post`, `gomp_sem_destroy`, `gomp_sem_getcount`.
- Native-sem mode supplies only `gomp_sem_wait`; the rest stay inline in `sem.h`.
- Fallback semaphore struct stores `pthread_mutex_t`, `pthread_cond_t`, and `int value`.

## Control Flow
- In fallback mode, `gomp_sem_wait` locks the mutex, waits on the condition variable until `value > 0`, decrements it, and unlocks.
- `gomp_sem_post` increments the value under the mutex, unlocks, then signals one waiter.
- `gomp_sem_getcount` returns the protected value or `-1` on lock/unlock failure.
- In native-sem mode, `gomp_sem_wait` loops on `sem_wait` to ignore `EINTR`.

## Dependencies
- Includes `libgomp.h`; fallback mode also includes `<stdlib.h>`.
- Works with declarations from `sem.h`.

## Integration Points
- Supplies the semaphore primitive used by the default POSIX barrier and thread-pool machinery.

## Risks
- The fallback path ignores many pthread error returns beyond an early exit, so failures are not surfaced richly.
- Native POSIX semaphores are treated as cancelable and interruptible, hence the retry loop.

## Test/Build Signals
- Build signal is correct selection of fallback versus native semaphore mode.
- Runtime signal is barrier/task synchronization working both on systems with and without reliable `sem_t`.

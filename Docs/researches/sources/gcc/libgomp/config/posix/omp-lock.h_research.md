# Research: sources/gcc/libgomp/config/posix/omp-lock.h

## Purpose
Defines ABI-visible OpenMP lock layouts for the default POSIX backend.

## Important APIs/Data Structures
- `omp_lock_25_t` is `pthread_mutex_t`; `omp_nest_lock_25_t` contains a mutex plus count.
- For OpenMP 3.0, `omp_lock_t` and `omp_nest_lock_t` are either `pthread_mutex_t`-based or `sem_t`-based depending on `HAVE_BROKEN_POSIX_SEMAPHORES`.
- When semaphores are unavailable, nested locks also carry an `owner` pointer.

## Control Flow
- No runtime logic; this file is purely about type layout.

## Dependencies
- Includes `<pthread.h>` and `<semaphore.h>`.

## Integration Points
- Must match the implementation choices in `lock.c`.
- Used by build tooling and exported OpenMP ABI consumers.

## Risks
- A mismatch between this header and `lock.c` would corrupt public lock objects.
- The semaphore fallback materially changes type size and behavior across builds.

## Test/Build Signals
- Build-system size/alignment probes and ABI compatibility checks are the main signals.

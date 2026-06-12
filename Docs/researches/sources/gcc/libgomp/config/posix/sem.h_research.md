# Research: sources/gcc/libgomp/config/posix/sem.h

## Purpose
Declares the default POSIX semaphore abstraction used internally by libgomp.

## Important APIs/Data Structures
- In fallback mode, `struct gomp_sem` contains a mutex, condition variable, and integer value, and `gomp_sem_t` aliases that struct.
- Otherwise, `gomp_sem_t` is `sem_t`.
- APIs: `gomp_sem_init`, `gomp_sem_wait`, `gomp_sem_post`, `gomp_sem_destroy`, `gomp_sem_getcount`.

## Control Flow
- Native-sem mode inlines init/post/destroy/getcount around `sem_*` functions and leaves wait in `sem.c`.
- Fallback mode uses out-of-line implementations for all operations.

## Dependencies
- Includes `<semaphore.h>` with default visibility pragmas and, in fallback mode, `<pthread.h>`.

## Integration Points
- Forms the semaphore backend for the default POSIX barrier and any other generic signaling code.

## Risks
- `sem_getvalue` behavior varies across platforms, and the interface already allows `-1` for failure.
- The ABI differs significantly between fallback and native modes, so all compilation units must agree on `HAVE_BROKEN_POSIX_SEMAPHORES`.

## Test/Build Signals
- Build signal is successful compilation in both semaphore modes.
- Runtime signal is correct semaphore behavior under signal interruption and contention.

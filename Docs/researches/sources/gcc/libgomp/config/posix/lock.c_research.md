# Research: sources/gcc/libgomp/config/posix/lock.c

## Purpose
Implements the public OpenMP lock and nested-lock APIs for the default POSIX backend, with support for both OpenMP 3.0 and older 2.5 ABI layouts.

## Important APIs/Data Structures
- `gomp_init_lock_30`, `gomp_destroy_lock_30`, `gomp_set_lock_30`, `gomp_unset_lock_30`, `gomp_test_lock_30`.
- Nested variants `gomp_*_nest_lock_30`.
- Older ABI variants `gomp_*_lock_25` and `gomp_*_nest_lock_25` under `LIBGOMP_GNU_SYMBOL_VERSIONING`.
- Uses `omp_lock_t`, `omp_nest_lock_t`, `omp_lock_25_t`, `omp_nest_lock_25_t` from `omp-lock.h`.

## Control Flow
- When `HAVE_BROKEN_POSIX_SEMAPHORES` is set, OpenMP 3.0 locks use `pthread_mutex_t`; otherwise they use `sem_t`.
- Nested locks track ownership via `gomp_icv(true)` and increment/decrement a recursion count around a single underlying primitive.
- OpenMP 2.5 nested locks use `PTHREAD_MUTEX_RECURSIVE` for initialization and simpler count handling.
- The bottom of the file either exports versioned symbols or plain aliases depending on the build configuration.

## Dependencies
- Defines `_XOPEN_SOURCE 600`, includes `libgomp.h`, and relies on pthreads/semaphores from surrounding headers.

## Integration Points
- Exposes the actual runtime entry points behind public `omp_*lock*` APIs.
- Must match the ABI layout definitions in `omp-lock.h`.

## Risks
- The semaphore-versus-mutex switch is correctness-critical because OpenMP 3.0 permits unlock by a different thread only for the internal nesting protocol, not for plain pthread mutex semantics.
- Nested-lock ownership uses the ICV pointer as identity; that assumption must remain stable.
- Versioned 2.5 versus 3.0 behavior must remain ABI-compatible for old binaries.

## Test/Build Signals
- Build signal is presence of recursive mutex support and optional symbol versioning.
- Runtime signal is the OpenMP explicit-lock test suite, especially nested and cross-version cases.

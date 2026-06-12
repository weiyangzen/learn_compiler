# Research: sources/gcc/libstdc++-v3/include/parallel/compatibility.h

## Purpose
This header provides low-level portability shims for atomic updates and cooperative yielding. It bridges GNU parallel mode to either compiler atomics or OpenMP critical sections, with platform-specific yielding for Windows vs. POSIX.

## Important APIs/data structures
- `__add_omp`: fallback atomic add implemented with `#pragma omp critical`.
- `__fetch_and_add`: lock-free atomic fetch-add when available, otherwise `__add_omp`.
- `__cas_omp`: fallback compare-and-swap implemented with `#pragma omp critical`.
- `__compare_and_swap`: lock-free CAS when available, otherwise `__cas_omp`.
- `__yield`: calls `Sleep(0)` on MinGW/Windows or `sched_yield()` elsewhere.

## Control flow
- Each atomic wrapper checks `__atomic_always_lock_free(sizeof(_Tp), __ptr)`.
- Fast path uses GCC `__atomic_*` builtins with acquire-release semantics.
- Slow path falls back to OpenMP critical regions.
- Yield path dispatches by platform preprocessor branches.

## Dependencies
- `parallel/types.h`
- `parallel/base.h`
- `sched.h` on non-Windows/non-Cygwin builds
- MinGW-specific declaration of `Sleep`

## Integration points
- `find.h` uses `__fetch_and_add` for dynamic block claiming.
- Work-stealing and other concurrent structures in the parallel subsystem can rely on these wrappers without hard-coding platform details.
- `__yield` is used by balanced quicksort’s helping/stealing loop.

## Risks
- OpenMP critical-section fallbacks can serialize heavily contended algorithms.
- Correctness depends on callers using compatible signed/integer-like types.
- Memory ordering differs subtly between the builtin and critical-section paths; the file assumes acquire-release is sufficient for its callers.

## Test/build signals
- Build signal depends on OpenMP and compiler atomic builtin availability.
- No local assertions, but runtime behavior is indirectly exercised by concurrent algorithms such as `find` and balanced quicksort.

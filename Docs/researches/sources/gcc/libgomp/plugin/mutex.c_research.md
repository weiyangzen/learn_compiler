# Research: sources/gcc/libgomp/plugin/mutex.c

## Purpose
This file provides a minimal fallback implementation of libgomp plugin mutex slow paths. It is intended for plugin-side use cases with short-lived spin-style locks, specifically to avoid depending on the fuller Linux mutex implementation used elsewhere in libgomp.

## Important APIs/Data Structures
- Exported slow-path helpers:
  - `gomp_mutex_lock_slow`
  - `gomp_mutex_unlock_slow`
- Key types and runtime hooks:
  - `gomp_mutex_t`
  - `GOMP_PLUGIN_fatal`
- Atomic primitive:
  - `__atomic_exchange_n`

## Control Flow
1. `gomp_mutex_lock_slow` is entered when the fast path has already observed the mutex as contended.
2. It loops while the previous value indicates the lock is held, sleeping briefly with `usleep(1)` between attempts.
3. Each retry uses `__atomic_exchange_n(..., __ATOMIC_ACQUIRE)` to attempt to acquire the mutex.
4. `gomp_mutex_unlock_slow` is marked unreachable for this configuration and aborts immediately via `GOMP_PLUGIN_fatal`.

## Dependencies
- Internal headers:
  - `config.h`
  - `libgomp.h`
- POSIX API:
  - `usleep`
- Build prerequisite:
  - `HAVE_SYNC_BUILTINS` must be defined or compilation fails with `#error`.

## Integration Points
- The actual fast-path lock operations live in a header-based implementation; this file only supplies the rare fallback functions.
- The comment states the current consumer is `simple_alloc`, implying managed-memory or allocator code in plugins depends on these routines.
- Plugin code using `gomp_mutex_t` can link against this reduced implementation without bringing in the heavier platform-specific mutex subsystem.

## Risks
- The implementation is intentionally minimal and uses polling plus `usleep(1)`, so it is not suitable for long critical sections or high-contention workloads.
- `gomp_mutex_unlock_slow` being fatal means the surrounding lock design assumes unlock never needs a slow path; a future mismatch in header logic would turn into a hard abort.
- The build hard-requires sync builtins, so portability to compilers/platforms without them is intentionally excluded.

## Test/Build Signals
- The `#error` provides a strong compile-time signal if the platform configuration is incompatible.
- Runtime coverage is likely indirect through allocator or plugin memory-management tests rather than dedicated mutex tests.
- Because this file only implements slow paths, ordinary uncontended testing may not exercise it; contention-oriented tests are needed for real validation.

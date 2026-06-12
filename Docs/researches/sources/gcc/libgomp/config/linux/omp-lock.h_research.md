# Research: sources/gcc/libgomp/config/linux/omp-lock.h

## Purpose
Provides build-time layout definitions for exported OpenMP lock types on Linux without exposing libgomp-private symbols.

## Important APIs/Data Structures
- `omp_lock_t` and `omp_lock_25_t` are both a single `int`.
- `omp_nest_lock_t` stores `int lock`, `int count`, and `void *owner`.
- `omp_nest_lock_25_t` stores only `int owner` and `int count`, matching the older ABI.

## Control Flow
- No runtime control flow; this header exists so build machinery can measure size and alignment.

## Dependencies
- None beyond the compiler; it intentionally avoids including private runtime headers.

## Integration Points
- Consumed during the build to derive ABI-visible lock sizes for OpenMP entry points.
- Must stay consistent with the actual Linux lock implementation strategy in libgomp.

## Risks
- Any mismatch between these typedefs and the runtime lock implementation would create ABI corruption across library boundaries.
- The comment documents the assumption that recursive locks need owner tracking in addition to the futex integer.

## Test/Build Signals
- Build-system probes that compute type size/alignment are the main signal.
- ABI regression tests or symbol-version compatibility checks would catch accidental layout drift.

# Research: sources/gcc/libgomp/config/posix/proc.c

## Purpose
Implements generic POSIX processor counting and dynamic thread heuristics using `sysconf` and optional load averages.

## Important APIs/Data Structures
- Public hooks: `gomp_init_num_threads`, `gomp_dynamic_max_threads`, `omp_get_num_procs`.
- Uses `gomp_global_icv` and current ICV state for thread-count decisions.

## Control Flow
- `gomp_init_num_threads` sets the default thread count from `_SC_NPROCESSORS_ONLN` when available.
- `gomp_dynamic_max_threads` clamps the configured thread count to online CPUs, optionally subtracts the 15-minute load average, and returns at least one.
- `omp_get_num_procs` returns online CPUs or falls back to `nthreads_var`.

## Dependencies
- Includes `libgomp.h`, `<unistd.h>`, `<stdlib.h>`, and optional load-average headers.

## Integration Points
- Used by startup code and OpenMP `omp_get_num_procs` on generic POSIX hosts.

## Risks
- The load-average heuristic is intentionally simplistic and may not reflect true scheduling capacity.
- On platforms without `_SC_NPROCESSORS_ONLN`, the result collapses to the configured thread count rather than hardware reality.

## Test/Build Signals
- Build signal is correct feature-test handling for `getloadavg`.
- Runtime signal is sane default thread counts and `OMP_DYNAMIC` behavior on host systems.

# Research: sources/gcc/libgomp/config/bsd/proc.c

## Purpose
This file provides BSD/POSIX-specific processor counting and dynamic-thread heuristics for libgomp.

## Important APIs/Data Structures
The important functions are the private `get_num_procs`, plus `gomp_init_num_threads`, `gomp_dynamic_max_threads`, and `omp_get_num_procs`. It uses `gomp_global_icv` and `gomp_icv(false)` rather than any custom data structure.

## Control Flow
Startup calls `gomp_init_num_threads`, which seeds the default thread count from `_SC_NPROCESSORS_ONLN` or `sysctl(HW_NCPU)`. Dynamic mode recomputes a thread cap from the current online CPU count minus the 15-minute load average, clamping to at least one thread.

## Dependencies
It depends on `unistd.h`, optional BSD `sysctl`, optional `getloadavg`, and libgomp's ICV structures.

## Integration Points
This is the host-side counterpart to accelerator or Linux processor-count logic. User-visible APIs such as `omp_get_num_procs` flow through this file on BSD-like systems.

## Risks
The load-average heuristic is intentionally approximate and documented as such. If system calls fail or return zero, the runtime falls back to previously configured thread counts, which can hide host probing failures.

## Test/Build Signals
Signals include correct default thread initialization on BSD hosts, plausible dynamic-thread counts under varying load, and successful compilation with or without optional `sysctl` and `getloadavg` support.

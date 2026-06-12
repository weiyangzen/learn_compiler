# Research: sources/gcc/libgomp/config/accel/proc.c

## Purpose
This file supplies the accelerator-target implementation of processor-count queries and dynamic-thread heuristics.

## Important APIs/Data Structures
The relevant APIs are `gomp_dynamic_max_threads` and `omp_get_num_procs`, both reading the current ICV state through `gomp_icv(false)`.

## Control Flow
Both functions return `nthreads_var` from the current ICV rather than probing hardware. The accelerator runtime therefore treats the configured OpenMP thread count as the effective processor count.

## Dependencies
It depends on `libgomp.h` and the internal control variable accessor `gomp_icv`.

## Integration Points
This file replaces host OS probing logic with a target-side interpretation suitable for accelerators that already know their usable thread count through launch configuration.

## Risks
Reporting configured threads as processor count is a policy choice, not a hardware measurement. It can mislead code that assumes `omp_get_num_procs` reflects physical availability rather than runtime limits.

## Test/Build Signals
Signals include stable return values matching the current ICV and successful aliasing of `omp_get_num_procs` for exported runtime use.

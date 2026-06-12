# Research: sources/gcc/libgfortran/intrinsics/cpu_time.c

## Purpose
This file implements the standard `CPU_TIME` intrinsic plus the older `SECOND`/`SECOND_SUB` compatibility entry points.

## Important APIs/Data Structures
The internal helper `__cpu_time_1` uses `gf_cputime` to obtain user and system CPU time components. Exported routines are `cpu_time_4`, `cpu_time_8`, optional `cpu_time_10`/`cpu_time_16`, `second_sub`, and `second`.

## Control Flow
`__cpu_time_1` requests user and system times and either sums them into seconds plus microseconds or reports failure with `sec = -1`. Each typed `cpu_time_*` wrapper converts that pair to a floating-point seconds value with microsecond scaling. `second_sub` and `second` are compatibility aliases layered over `cpu_time_4`.

## Dependencies
The file depends on `libgfortran.h` and `time_1.h` for `gf_cputime`, plus feature macros for extended real kinds.

## Integration Points
This file is one of the standard time/query primitives used by Fortran code. The older `SECOND` entry points are preserved here so the same timing backend serves both standards-based and compatibility APIs.

## Risks
All precision and error semantics depend on `gf_cputime`. On targets where CPU time is unavailable or coarse, the runtime returns `-1` rather than raising an error. Casting through different real kinds can also expose rounding differences.

## Test/Build Signals
Build signals are the availability of `gf_cputime` and optional real kinds. Runtime tests should cover successful timing, failure propagation, and consistency between `CPU_TIME` and `SECOND`.

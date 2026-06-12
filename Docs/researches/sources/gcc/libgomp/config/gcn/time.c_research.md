# Research: sources/gcc/libgomp/config/gcn/time.c

## Purpose
This file implements OpenMP wall-clock timing on AMD GCN using device realtime counters.

## Important APIs/Data Structures
The important APIs are `omp_get_wtime` and `omp_get_wtick`, with `RTC_TICKS` selecting a conversion factor for RDNA3 vs earlier assumptions.

## Control Flow
`omp_get_wtime` issues the appropriate device instruction to fetch a 64-bit realtime counter, waits for the result, and multiplies by the seconds-per-tick constant. `omp_get_wtick` returns that same constant directly.

## Dependencies
It depends on `libgomp.h` and target ISA support for `s_sendmsg_rtn_b64` or `s_memrealtime`.

## Integration Points
This file backs standard OpenMP timing queries inside target code and exposes them through the same aliases as host runtimes.

## Risks
The comment notes an unresolved APU-specific frequency issue, so absolute timing can be inaccurate on some hardware classes. The frequency model is compile-time, not dynamically probed.

## Test/Build Signals
Signals include monotonic device timestamps, plausible tick conversion, and correct assembly selection for RDNA3 vs non-RDNA3 builds.

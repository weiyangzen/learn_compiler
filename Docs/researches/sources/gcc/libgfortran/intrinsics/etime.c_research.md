# Research: sources/gcc/libgfortran/intrinsics/etime.c

## Purpose
This file implements the nonstandard `ETIME` intrinsic, returning cumulative user and system CPU time rather than deltas.

## Important APIs/Data Structures
The exported interfaces are `etime_sub(gfc_array_r4 *t, GFC_REAL_4 *result)` and `etime(gfc_array_r4 *t)`. It uses `gf_cputime` from `time_1.h` and writes into a rank-1 real descriptor.

## Control Flow
The subroutine validates that the target array has at least two elements, calls `gf_cputime`, converts user and system time to seconds, writes them into the descriptor with stride awareness, and stores their sum in `result`. On failure it writes `-1` across all outputs. The function form delegates to the subroutine and returns the total.

## Dependencies
It depends on `libgfortran.h`, `time_1.h`, and the `gf_cputime` backend.

## Integration Points
`ETIME` shares the same timing backend as `CPU_TIME` and `DTIME` but preserves its own historical API contract: cumulative user/system split in an output array plus total return value.

## Risks
Like `DTIME`, the routine hard-errors on an undersized result array. Precision and failure behavior inherit directly from `gf_cputime`, and only `REAL(4)` output is supported here.

## Test/Build Signals
Tests should cover successful cumulative timing, error signaling for small arrays, backend failure propagation, and consistency between the array contents and the returned total.

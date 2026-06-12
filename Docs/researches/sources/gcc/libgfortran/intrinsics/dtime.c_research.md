# Research: sources/gcc/libgfortran/intrinsics/dtime.c

## Purpose
This file implements the nonstandard `DTIME` intrinsic, which reports elapsed user time, system time, and total CPU time since the previous call.

## Important APIs/Data Structures
Exports are `dtime_sub(gfc_array_r4 *t, GFC_REAL_4 *result)` and `dtime(gfc_array_r4 *t)`. The implementation uses a process-wide mutex `dtime_update_lock` and static previous CPU-time snapshots `us`, `uu`, `ss`, and `su`.

## Control Flow
The subroutine first checks that the result array has at least two elements. Under the mutex it calls `gf_cputime`, computes deltas from the previous snapshot, updates the saved baseline, and writes user/system deltas into the array and total time into `result`. On backend failure it returns `-1` for all outputs. The function form just calls the subroutine and returns the total.

## Dependencies
It depends on `libgfortran.h`, `time_1.h`, `<gthr.h>`, and the `gf_cputime` backend.

## Integration Points
This is a stateful compatibility intrinsic layered over the same CPU-time backend used by `CPU_TIME`, but unlike `CPU_TIME` it tracks deltas across calls and therefore owns process-global mutable state.

## Risks
The global baseline means calls from different threads or unrelated library users share state, though the mutex at least makes updates consistent. The descriptor extent check is a hard runtime error. The first call semantics depend on the zero-initialized static baseline rather than an explicit initialization phase.

## Test/Build Signals
Tests should verify first-call behavior, repeated-call delta behavior, thread serialization, insufficient output array handling, and parity with raw `gf_cputime` trends.

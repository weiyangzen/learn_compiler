# Research: sources/gcc/libgfortran/intrinsics/kill.c

## Purpose
This file implements the g77 `KILL` intrinsic, exposing `kill(2)` through Fortran function and subroutine forms.

## Important APIs/Data Structures
The exports are `kill_sub` and `PREFIX(kill)`, both using `GFC_INTEGER_4` arguments for PID and signal and translating results to `0` or `errno`.

## Control Flow
The subroutine calls `kill(pid, signal)` and stores either zero or `errno` in the optional status argument. The function form duplicates the same host call and returns the translated status.

## Dependencies
It depends on `libgfortran.h`, `<errno.h>`, `<signal.h>`, and `HAVE_KILL`.

## Integration Points
This is part of the POSIX process-control compatibility set. The runtime does not abstract signals further; it simply exposes host semantics to Fortran callers.

## Risks
Signal delivery and permission behavior are host-defined. The intrinsic also uses only 32-bit integer arguments, which is fine on typical POSIX systems but is still a fixed ABI choice.

## Test/Build Signals
Tests should use benign targets such as the current process with signal `0` where supported, and subprocess harnesses for real signal delivery cases.

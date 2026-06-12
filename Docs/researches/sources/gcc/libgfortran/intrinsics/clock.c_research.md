# Research: sources/gcc/libgfortran/intrinsics/clock.c

## Purpose
This file implements the g77 compatibility intrinsics `MCLOCK` and `MCLOCK8`.

## Important APIs/Data Structures
The exports are `mclock(void)` and `mclock8(void)`, returning `GFC_INTEGER_4` and `GFC_INTEGER_8` respectively. Both wrap the C library `clock()` function.

## Control Flow
Each function simply calls `clock()` and casts the result to the desired Fortran integer kind. There is no scaling, validation, or overflow handling in this file.

## Dependencies
It depends on `libgfortran.h` and `<time.h>`.

## Integration Points
This is a compatibility layer for older GNU Fortran code. Any semantic interpretation of `clock()` ticks versus seconds is left to callers or to the historic intrinsic contract.

## Risks
The main risk is portability of `clock_t` width and meaning. Large runtimes can overflow the 32-bit variant, and target differences in what `clock()` measures are inherited directly.

## Test/Build Signals
Build success is trivial. Runtime tests should mainly check that both entry points link and return monotonically nondecreasing values under normal execution.

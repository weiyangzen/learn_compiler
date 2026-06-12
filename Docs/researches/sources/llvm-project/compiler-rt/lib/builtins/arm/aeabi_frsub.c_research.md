# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_frsub.c

## Purpose
Implements single reversed subtraction helper in C.

## Important APIs/Data Structures
Exports `__aeabi_frsub(fp_t a, fp_t b)` and declares `__aeabi_fsub`.

## Control Flow
Delegates to `__aeabi_fsub(b, a)`.

## Dependencies
Defines `SINGLE_PRECISION` and includes `../fp_lib.h`.

## Integration Points
ARM EABI runtime symbol for reversed single-precision subtraction.

## Risks
All IEEE details are inherited from the underlying subtraction helper.

## Test/Build Signals
Test finite values, signed zeros, infinities, and NaNs against reversed operand subtraction.

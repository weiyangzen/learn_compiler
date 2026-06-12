# Research: sources/linux/arch/powerpc/math-emu/fsqrt.c

## Purpose
Computes square root for a double-precision operand in software and raises PowerPC invalid flags for negative non-zero inputs and NaNs.

## Important APIs/Data Structures
Important APIs are `FP_SQRT_D`, `FP_SET_EXCEPTION(EFLAG_VXSQRT)`, `FP_SET_EXCEPTION(EFLAG_VXSNAN)`, and `__FP_PACK_D`.

## Control Flow
The helper unpacks the source, flags invalid for negative non-zero or NaN inputs, runs the soft-fp square-root operation, packs the double result, and returns accumulated exceptions.

## Dependencies
Depends on soft-fp double support and FPSCR exception definitions.

## Integration Points
Selected by `math.c` for `FSQRT`.

## Risks
The explicit pre-checks must stay consistent with whatever the underlying soft-fp sqrt does on special values; duplicate or missing invalid flags are the main semantic risk.

## Test/Build Signals
Built in the common object set.

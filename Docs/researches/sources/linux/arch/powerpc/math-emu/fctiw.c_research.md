# Research: sources/linux/arch/powerpc/math-emu/fctiw.c

## Purpose
Converts a double-precision operand to a 32-bit integer word and stores it in the low half of the destination FPR image.

## Important APIs/Data Structures
Important APIs are `FP_UNPACK_DP` and `FP_TO_INT_D(r, B, 32, 1)`. The destination layout is raw `u32 *frD`, with the converted integer placed into `frD[1]`.

## Control Flow
The helper unpacks the source double, converts it to a 32-bit integer using the current FP rounding mode, stores the result into the low word of the destination register image, and returns 0.

## Dependencies
Depends on soft-fp double support and the global FPSCR rounding state used by `FP_TO_INT_D`.

## Integration Points
Selected by `math.c` for `FCTIW`.

## Risks
The file declares exception state but returns 0 unconditionally, so any soft-fp conversion exceptions are not propagated through the normal `record_exception()` path. That makes this leaf semantically thinner than the arithmetic helpers.

## Test/Build Signals
Built only in full emulation mode.

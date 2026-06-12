# Research: sources/linux/arch/powerpc/math-emu/fnmsubs.c

## Purpose
Single-result negated multiply-subtract helper, combining the B sign adjustment from `fnmsub.c` with single-precision result packing.

## Important APIs/Data Structures
Important data and APIs are identical to `fnmsub.c`, except for the final `__FP_PACK_DS` single-result output stage.

## Control Flow
The helper unpacks operands, handles invalid edge cases, adjusts B sign for subtract semantics, computes the add, negates the final non-NaN sign, packs as single, and returns exception bits.

## Dependencies
Depends on soft-fp double and single support headers.

## Integration Points
Connected to `FNMSUBS` in `math.c`.

## Risks
This file carries the highest chance of sign-sequencing bugs because it combines both intermediate and final sign manipulation with output rounding.

## Test/Build Signals
Built only in full emulation mode.

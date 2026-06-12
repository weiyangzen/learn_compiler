# Research: sources/linux/arch/mips/math-emu/dp_div.c

## Purpose
- Implements software double-precision division.

## Important APIs/Data Structures
- `ieee754dp_div()` performs classification, exponent arithmetic, restoring-style quotient generation, sticky-bit handling, and final formatting.
- It sets IEEE754 exception flags for invalid operations and divide-by-zero through helper routines.

## Control Flow
- The function resolves exceptional classes first, then normalizes operands, generates the quotient one bit at a time into a rounded mantissa, renormalizes, and formats the result.

## Dependencies
- Depends on double-precision helper macros and exception-state helpers from the IEEE754 core.

## Integration Points
- Used by `cp1emu.c` for `div.d` and by `dp_sqrt.c` during iterative refinement.

## Risks
- Division is especially sensitive to quotient/sticky handling; subtle off-by-one errors typically appear near rounding boundaries.

## Test/Build Signals
- Important tests include divide-by-zero, infinity/zero interactions, denormals, and hard rounding cases.

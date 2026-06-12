# Research: sources/linux/arch/powerpc/math-emu/fnmsub.c

## Purpose
Implements the negated multiply-subtract form by adjusting B’s sign before the add stage and negating the final non-NaN result.

## Important APIs/Data Structures
Important state includes the unpacked B operand whose sign is toggled unless B is NaN, plus the final `R_s ^= 1` step after the add.

## Control Flow
The function unpacks operands, flags `inf * 0`, multiplies A and C, conditionally flips B’s sign to model subtract semantics, flags opposite-signed infinity addition, adds the terms, negates the final non-NaN result sign, packs, and returns exceptions.

## Dependencies
Depends on the same soft-fp double support as the rest of the family.

## Integration Points
Selected by `math.c` for `FNMSUB`.

## Risks
This is the sign-heaviest variant in the family, so accidental reordering of the B sign toggle and final sign inversion would silently break instruction semantics.

## Test/Build Signals
Included only in the full emulation object list.

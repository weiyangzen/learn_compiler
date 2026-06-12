# Research: sources/linux/arch/mips/math-emu/dp_2008class.c

## Purpose
- Classifies a double-precision IEEE754 value into the IEEE 754-2008 10-bit class mask used by newer MIPS floating-point instructions.

## Important APIs/Data Structures
- `ieee754dp_2008class()` explodes `union ieee754dp` into sign/class components and returns bit positions for signaling NaN, quiet NaN, infinities, normals, denormals, and zeros.
- The implementation relies on the `COMPXDP` and `EXPLODEXDP` helper macros from `ieee754dp.h`.

## Control Flow
- After decomposing the operand, a `switch` maps the internal class code plus sign into the outward-facing bitmask layout.

## Dependencies
- Depends entirely on the shared IEEE754 double-precision helper macros and enum values.

## Integration Points
- Called from `cp1emu.c` when emulating the MIPS R6 `fclass.d` instruction.

## Risks
- Any mismatch in class-to-bit encoding would surface as architecturally wrong results even though ordinary arithmetic still appears correct.

## Test/Build Signals
- Useful tests cover every special class and both signs, especially denormals and signaling NaNs.

# Research: sources/linux/arch/mips/math-emu/dp_rint.c

## Purpose
- Rounds a double-precision value to an integral-valued double according to the current IEEE754 rounding mode.

## Important APIs/Data Structures
- `ieee754dp_rint()` extracts residue, round, sticky, and odd bits from `union ieee754dp` before applying `ieee754_csr.rm`.
- The function returns a double result by rebuilding through `ieee754dp_flong()` and restores the original sign bit.

## Control Flow
- Special classes are returned or signaled first; finite non-integral values then compute rounding metadata, increment the integer magnitude according to rounding mode, set `INEXACT` if needed, and rebuild the result.

## Dependencies
- Depends on `ieee754_csr`, double decomposition macros, and the integer-to-double helper in `dp_flong.c`.

## Integration Points
- Used by `cp1emu.c` for the MIPS R6 `rint.d` instruction.

## Risks
- Correct handling of tiny magnitudes, ties-to-even, and sign-preserved zero is rounding-mode sensitive.

## Test/Build Signals
- Tests should cover all four rounding modes, tie cases, tiny magnitudes, and already-integral inputs.

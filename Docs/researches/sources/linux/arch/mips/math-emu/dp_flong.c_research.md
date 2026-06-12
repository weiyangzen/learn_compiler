# Research: sources/linux/arch/mips/math-emu/dp_flong.c

## Purpose
- Converts a 64-bit signed integer into IEEE754 double precision.

## Important APIs/Data Structures
- `ieee754dp_flong()` mirrors the 32-bit conversion path but handles full `s64` range and uses extended guard/round/sticky space before formatting.
- It special-cases `0`, `±1`, and `±10` and safely handles the most negative 64-bit integer.

## Control Flow
- After sign extraction, the function either shifts down large magnitudes with sticky preservation or shifts up smaller ones to normalize, then delegates rounding/encoding to `ieee754dp_format()`.

## Dependencies
- Depends on the shared IEEE754 double-precision formatting code and constants.

## Integration Points
- Used by `cp1emu.c` for `cvt.d.l` and for helpers like `dp_rint.c` that round then rebuild a double from an integer magnitude.

## Risks
- Correct sticky-bit preservation when downshifting large values is essential for exact rounding.

## Test/Build Signals
- Tests should include `LLONG_MIN`, boundary values around 53-bit precision loss, and sign symmetry.

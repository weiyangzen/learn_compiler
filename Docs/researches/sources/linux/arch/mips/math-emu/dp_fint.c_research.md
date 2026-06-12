# Research: sources/linux/arch/mips/math-emu/dp_fint.c

## Purpose
- Converts a 32-bit integer into IEEE754 double precision.

## Important APIs/Data Structures
- `ieee754dp_fint()` special-cases `0`, `±1`, and `±10`, then normalizes the remaining integer into `union ieee754dp` form.
- It uses `builddp()` and canonical constant constructors like `ieee754dp_zero()` and `ieee754dp_one()`.

## Control Flow
- The function determines sign, safely handles the most negative integer, shifts the magnitude until the hidden bit is aligned, and builds the final encoded double.

## Dependencies
- Depends on the common double-precision constructors and format constants.

## Integration Points
- Called from `cp1emu.c` when emulating conversions from word integer format to double or through other helper paths that need exact small integer constants.

## Risks
- Sign handling for the most negative input is the main corner case; mistakes there would overflow or misencode one value.

## Test/Build Signals
- Tests should cover `INT_MIN`, `0`, small constants, and a spread of positive/negative integers.

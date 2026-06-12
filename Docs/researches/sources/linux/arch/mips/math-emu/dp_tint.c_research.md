# Research: sources/linux/arch/mips/math-emu/dp_tint.c

## Purpose
- Converts a double-precision value to a 32-bit integer according to the active rounding mode.

## Important APIs/Data Structures
- `ieee754dp_tint()` derives residue, round, sticky, and odd bits, applies `ieee754_csr.rm`, and signals invalid or inexact conditions as required.
- It uses helper return constructors like `ieee754si_overflow()` and `ieee754si_indef()` for exceptional results.

## Control Flow
- After class checks, the function either shifts the mantissa into integer position or rounds from a fractional representation, then validates the 32-bit range and returns a signed integer.

## Dependencies
- Depends on the common IEEE754 CSR state and double-precision decomposition macros.

## Integration Points
- Used by `cp1emu.c` for `cvt.w.d` and round/trunc/floor/ceil-to-word instruction variants.

## Risks
- Boundary handling around `INT_MIN`, overflow after rounding, and inexact flag behavior are the main architectural traps.

## Test/Build Signals
- Tests should cover all rounding modes, NaNs/infinities, just-out-of-range values, and exact boundary integers.

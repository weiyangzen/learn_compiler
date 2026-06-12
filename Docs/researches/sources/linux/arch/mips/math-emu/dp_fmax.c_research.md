# Research: sources/linux/arch/mips/math-emu/dp_fmax.c

## Purpose
- Implements IEEE754-2008 `maxNum` and maximum-absolute-value selection for double precision.

## Important APIs/Data Structures
- `ieee754dp_fmax()` selects the greater numeric operand while preferring numbers over quiet NaNs and signaling invalid on signaling NaNs.
- `ieee754dp_fmaxa()` returns the operand with greater magnitude, again preserving IEEE754 NaN rules.

## Control Flow
- Both functions resolve NaN, infinity, zero, and denormal cases first, then compare sign, exponent, and mantissa according to either numeric or magnitude ordering.

## Dependencies
- Built on the common double-precision decomposition macros and NaN exception helpers.

## Integration Points
- Called from `cp1emu.c` for MIPS R6 `fmax.d` and `fmaxa.d` instructions.

## Risks
- IEEE754-2008 max semantics differ subtly from plain relational max, especially around quiet NaNs and signed zero.

## Test/Build Signals
- Coverage should include both NaN classes, equal magnitudes with opposite signs, infinities, and signed-zero behavior.

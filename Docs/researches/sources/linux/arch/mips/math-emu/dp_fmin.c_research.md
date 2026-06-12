# Research: sources/linux/arch/mips/math-emu/dp_fmin.c

## Purpose
- Implements IEEE754-2008 `minNum` and minimum-absolute-value selection for double precision.

## Important APIs/Data Structures
- `ieee754dp_fmin()` selects the smaller numeric operand while preferring numbers over quiet NaNs and signaling invalid on signaling NaNs.
- `ieee754dp_fmina()` returns the operand with smaller magnitude under the same NaN rules.

## Control Flow
- The implementation parallels `dp_fmax.c`: exceptional classes are handled first, then sign, exponent, and mantissa decide the winning operand under either numeric or magnitude ordering.

## Dependencies
- Depends on shared IEEE754 double-precision macros and exception helpers.

## Integration Points
- Used by `cp1emu.c` for MIPS R6 `fmin.d` and `fmina.d` emulation.

## Risks
- Signed-zero and NaN behavior are easy to get wrong if treated like ordinary integer comparisons.

## Test/Build Signals
- The strongest tests are NaN cases, infinities, magnitude ties, and sign-sensitive zero comparisons.

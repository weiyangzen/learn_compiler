# Research: sources/linux/arch/mips/math-emu/dp_add.c

## Purpose
- Implements software double-precision addition for the MIPS IEEE754 emulation layer.

## Important APIs/Data Structures
- `ieee754dp_add()` operates on `union ieee754dp` values and uses helper macros for decomposition, denormal normalization, sticky-bit shifts, and final formatting.
- It updates exception state through `ieee754_clearcx()` and related IEEE754 helpers.

## Control Flow
- The function first resolves NaN, infinity, and zero corner cases, then aligns mantissas, adds or subtracts depending on operand signs, normalizes the result, and formats the rounded output.

## Dependencies
- Depends on the common double-precision IEEE754 support macros and status-register helpers.

## Integration Points
- Used directly by `cp1emu.c` for `add.d` and indirectly by other helpers such as legacy absolute-value or subtraction code paths.

## Risks
- Alignment, sticky-bit, or sign-handling mistakes lead to numerically plausible but architecturally wrong answers.

## Test/Build Signals
- Tests should include cancellation, signed zero, NaN propagation, denormals, and exponent-gap cases.

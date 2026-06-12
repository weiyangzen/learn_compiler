# Research: sources/linux/arch/mips/math-emu/dp_mul.c

## Purpose
- Implements software double-precision multiplication.

## Important APIs/Data Structures
- `ieee754dp_mul()` decomposes operands, multiplies widened mantissas into a 64-bit rounded product with sticky tracking, and formats the result.
- It uses helper macros like `DPXMULT` and IEEE754 exception-state helpers.

## Control Flow
- The function first resolves exceptional classes, computes the result sign and exponent, multiplies partial mantissa words, folds lower bits into a sticky flag, normalizes, and formats.

## Dependencies
- Depends on the shared IEEE754 double-precision infrastructure.

## Integration Points
- Used directly by `cp1emu.c` for `mul.d` and indirectly by `dp_sqrt.c` and fused multiply-add code.

## Risks
- The multiply path is sensitive to sticky-bit folding and normalization width; off-by-one errors typically appear near half-ULP boundaries.

## Test/Build Signals
- Useful tests include zero/infinity invalid combinations, denormal multiplication, and rounding-boundary products.

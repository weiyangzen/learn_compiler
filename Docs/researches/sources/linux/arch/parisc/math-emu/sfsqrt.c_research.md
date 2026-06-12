# Research: sources/linux/arch/parisc/math-emu/sfsqrt.c

## Purpose
Implements single-precision floating-point square root for the PA-RISC software FPU.

## Important APIs/Data Structures
Exported entry point: `sgl_fsqrt()`.
Important locals: source/result words, unbiased exponent tracking, iterative bit generator `newbit`, trial `sum`, and `guardbit` used in the inexact rounding path.
The implementation depends on `Sgl_*` helpers for NaN tests, normalization, shifting, and result packing.

## Control Flow
The function first handles NaN, infinity, zero, and negative-input invalid cases. For positive finite inputs it normalizes the operand, adjusts for odd/even exponent alignment, and then runs a digit-by-digit square-root construction loop that builds the result mantissa one bit at a time.
If a nonzero remainder remains, it performs the architecture’s rounding-mode-specific increment logic, potentially raises `INEXACTEXCEPTION`, and then stores the rebased exponent and mantissa.

## Dependencies
Direct includes: `float.h`, `sgl_float.h`.
It depends on shared trap/flag macros and the single-format normalization helpers.

## Integration Points
`fpudispatch.c` calls this routine from `decode_0c()` for `FSQRT`. The function is one of the unary arithmetic leaf operations in the software FPU.

## Risks
The core square-root loop is intentionally low-level and only lightly commented in the source. That makes algorithmic maintenance harder, especially around exponent parity adjustment and inexact rounding.

## Test/Build Signals
Build signal: successful compilation of the bit-by-bit root generator.
Behavioral signals: negative input invalid traps, exact powers-of-four, denormal inputs, and inexact rounding outcomes under different rounding modes.

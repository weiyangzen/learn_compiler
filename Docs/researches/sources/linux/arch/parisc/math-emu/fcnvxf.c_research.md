# Research: sources/linux/arch/parisc/math-emu/fcnvxf.c

## Purpose
- Implements signed fixed-point to floating-point conversions for single and double precision destinations.
- Handles 32-bit and 64-bit signed integer sources, including sign extraction, magnitude normalization, and inexact rounding.

## Important APIs/Data Structures
- Exposes `sgl_to_sgl_fcnvxf`, `sgl_to_dbl_fcnvxf`, `dbl_to_sgl_fcnvxf`, and `dbl_to_dbl_fcnvxf`.
- Uses `Int_negate` and `Dint_negate` to convert negative inputs into magnitudes while preserving a separate sign bit in the float result.
- Uses `Find_ms_one_bit` to find the top set bit and shared rounding helpers like `Sgl_roundnearest_from_int`, `Sgl_roundnearest_from_dint`, and `Dbl_roundnearest_from_dint`.
- Two-word signed integer helpers `Dint_copyfromptr`, `Dint_setone_sign`, and `Shiftdouble` support the 64-bit source cases.

## Control Flow
- Each function first sets the destination sign bit from the integer sign and converts the source to magnitude form, with an early zero return for zero inputs.
- It then locates the most significant set bit, left-justifies the magnitude so the leading one is in the normalized mantissa position, and writes exponent plus mantissa into the target float format.
- The 64-bit source variants have separate normalization paths depending on whether the high word is zero, because the top bit might live entirely in the second word.
- If discarded bits remain after packing the mantissa, the function rounds according to the active mode and raises or signals inexact.
- The double-to-single path includes an extra post-rounding overflow check because incrementing the rounded integer result can wrap the 32-bit destination range.

## Dependencies
- Includes `float.h`, `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`.
- Depends on shared normalization and rounding macros plus PA-RISC doubleword shift helpers.

## Integration Points
- Provides the signed fixed-to-float opcode handlers used by the math emulator dispatcher.
- Complements the reverse signed conversion families in `fcnvfx.c` and `fcnvfxt.c`.

## Risks
- Negative minimum-value handling relies on two’s-complement negation helpers and special left-shift behavior when the top bit is already at the edge of the representable range.
- The 64-bit source normalization paths are complex because they combine cross-word shifts with sign-preserving magnitude conversion.
- Rounding bugs would tend to affect only large integers whose low bits exceed the float mantissa capacity, making them easy to miss without targeted tests.

## Test/Build Signals
- Build signal is successful compilation of all four signed fixed-to-float handlers.
- Runtime confirmation comes from correct sign handling, exact powers-of-two conversion, and nearest/plus/minus rounding on large signed integers.
- Regressions would show up as wrong exponents for high-bit values, incorrect handling of negative minimum integers, or off-by-one ulp rounding on 64-bit sources.

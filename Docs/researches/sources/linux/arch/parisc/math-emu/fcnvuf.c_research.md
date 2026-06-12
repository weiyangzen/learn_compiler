# Research: sources/linux/arch/parisc/math-emu/fcnvuf.c

## Purpose
- Implements unsigned fixed-point to floating-point conversions for both single and double precision results.
- Covers 32-bit and 64-bit unsigned integer sources with exact or rounded conversion into the target floating-point format.

## Important APIs/Data Structures
- Exposes `sgl_to_sgl_fcnvuf`, `sgl_to_dbl_fcnvuf`, `dbl_to_sgl_fcnvuf`, and `dbl_to_dbl_fcnvuf`.
- Uses `Find_ms_one_bit` to locate the highest set bit and derive the destination exponent.
- Uses `Sgl_roundnearest_from_suint`, `Sgl_roundnearest_from_duint`, `Dbl_roundnearest_from_duint`, and inexact predicates from `cnv_float.h`.
- `Duint_copyfromptr` and `Duint_copytoptr` bridge the two-word unsigned integer representation used for 64-bit inputs.

## Control Flow
- Each function returns zero immediately for a zero integer source.
- Otherwise it finds the most significant set bit, left-justifies the integer so the leading one lands in the normalized mantissa position, and then writes exponent and mantissa fields into the float result.
- The 64-bit source variants split their behavior depending on whether the high word is zero, because that changes both the normalization shift and the final exponent bias adjustment.
- If lower bits are discarded while narrowing into the target mantissa width, the function rounds according to the active mode and may raise or signal inexact.
- The double-destination paths are usually exact for 32-bit inputs but still check inexactness for 64-bit inputs whose low bits exceed the destination mantissa capacity.

## Dependencies
- Includes `float.h`, `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`.
- Depends on shared integer normalization, shift, and rounding helpers from the conversion header.

## Integration Points
- Supplies the fixed-to-float opcode handlers for unsigned integer sources in the emulator dispatcher.
- Its normalization logic complements the reverse-direction converters in `fcnvfu.c`/`fcnvfut.c`.

## Risks
- The hand-rolled leading-one search and cross-word left-justification are sensitive to 32-bit word assumptions and operator precedence.
- Different source widths share very similar logic but not identical shift sequences, so consistency bugs can hide in only one width combination.
- Inexact handling only appears when bits fall off the mantissa, so sparse tests may miss mistakes for large 64-bit values.

## Test/Build Signals
- Build signal is successful compilation of all four fixed-to-float conversion handlers.
- Runtime confirmation comes from correct exponent placement, normalization, and nearest-even rounding on large unsigned integers.
- Regressions would show up as wrong powers-of-two boundaries or incorrect conversion of 64-bit values with high bits set near the mantissa limit.

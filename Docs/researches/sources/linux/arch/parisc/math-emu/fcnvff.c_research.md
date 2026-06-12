# Research: sources/linux/arch/parisc/math-emu/fcnvff.c

## Purpose
- Implements floating-point format-to-format conversions between single and double precision.
- Handles NaN, infinity, denormal, overflow, underflow, and inexact signaling during width changes.

## Important APIs/Data Structures
- `sgl_to_dbl_fcnvff()` converts single to double.
- `dbl_to_sgl_fcnvff()` converts double to single.
- Uses conversion macros from `cnv_float.h`, especially `Sgl_to_dbl_*`, `Dbl_to_sgl_*`, and `Dbl_to_sgl_denormalized`.
- Tracks `guardbit`, `stickybit`, `inexact`, and `lsb_odd` during double-to-single rounding.

## Control Flow
- `sgl_to_dbl_fcnvff` mostly widens the payload: it special-cases NaN/infinity, normalizes denormals if needed, then copies sign, adjusts exponent bias, and moves mantissa bits into the wider format.
- `dbl_to_sgl_fcnvff` is more involved: it handles NaN/infinity first, computes the destination exponent, then either extracts a normalized mantissa or goes through the denormalized-result helper when the exponent is too small.
- If bits are discarded, it rounds according to the current mode, checks for mantissa overflow after rounding, then decides between normal result, overflow, or underflow behavior.
- Trap-enabled overflow/underflow may return `UNIMPLEMENTEDEXCEPTION`, wrapped exponent exceptions, or combined overflow/inexact and underflow/inexact codes; trap-disabled paths set flags and synthesize infinity/largest or denormal/signed-zero results.

## Dependencies
- Includes `float.h`, `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`.
- Relies on the conversion macro layer plus `Sgl_setoverflow`, `Sgl_setwrapped_exponent`, and exception flag helpers from `float.h`.

## Integration Points
- Provides the emulator backend for PA-RISC float-format conversion opcodes (`FCNVFF` family) via the dispatcher.
- Shares its underflow/overflow result policy with the arithmetic handlers so `decode_exc.c` can process return codes consistently.

## Risks
- The narrowing path contains the most policy: denormal result synthesis, tie-to-even rounding, and trap-enabled wrapped exponent behavior all interact.
- Returning `UNIMPLEMENTEDEXCEPTION` for gross overflow/underflow under traps means callers must be prepared for conversion operations that the emulator still declines to complete fully.
- Because widening is mostly exact while narrowing is not, a bug can hide on only one direction of conversion.

## Test/Build Signals
- Build signal is successful compilation of both conversion directions.
- Runtime confirmation comes from exact single-to-double widening, correct double-to-single rounding, and correct NaN/infinity propagation.
- Regressions would show up near the smallest/large single boundaries, especially in trap-enabled underflow and overflow cases.

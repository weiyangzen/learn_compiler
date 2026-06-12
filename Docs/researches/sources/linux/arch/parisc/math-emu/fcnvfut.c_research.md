# Research: sources/linux/arch/parisc/math-emu/fcnvfut.c

## Purpose
- Implements floating-point to unsigned fixed-point conversions with truncation instead of rounding.
- Provides the unsigned-truncating variants for single/double sources and 32-bit/64-bit integer destinations.

## Important APIs/Data Structures
- Exposes `sgl_to_sgl_fcnvfut`, `sgl_to_dbl_fcnvfut`, `dbl_to_sgl_fcnvfut`, and `dbl_to_dbl_fcnvfut`.
- Reuses the same unsigned extraction helpers from `cnv_float.h` as `fcnvfu.c`, but intentionally skips any rounding step.
- Invalid overflow or negative-source cases saturate to `0` or all-ones depending on sign and destination width.

## Control Flow
- Each function computes the unbiased exponent and first checks whether the source magnitude exceeds the representable unsigned range.
- If the exponent is non-negative and the source is non-negative, it exposes the hidden bit, extracts the integer bits, stores the truncated result, and then only checks whether discarded bits require an inexact signal/flag.
- If the exponent is negative, it stores zero immediately and treats any non-zero source payload as an inexact conversion.
- Negative sources with non-negative exponents are invalid and return zero after flagging or trapping invalid.
- No path performs nearest/plus/minus rounding; the only post-conversion logic is flagging inexactness.

## Dependencies
- Includes `float.h`, `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`.
- Depends on the same `Suint_from_*`, `Duint_from_*`, and inexact-test macros as the rounded unsigned conversion file.

## Integration Points
- Provides the truncating unsigned-conversion opcode handlers reached through the emulator dispatcher.
- Complements `fcnvfu.c` by offering the “truncate regardless of rounding mode” behavior for the related instruction forms.

## Risks
- The file is intentionally repetitive; policy drift relative to `fcnvfu.c` is a maintenance risk if one file changes saturation or invalid handling independently.
- Because truncation ignores the active rounding mode, callers must dispatch to the correct opcode-specific function or they will get silently different results.

## Test/Build Signals
- Build signal is successful compilation of all four truncating handlers.
- Runtime confirmation comes from zero fractional rounding effect, correct invalid saturation for negatives/overflow, and correct inexact signaling when bits are dropped.
- Regressions would show up as accidental rounding or mismatched invalid behavior compared with the rounded unsigned conversions.

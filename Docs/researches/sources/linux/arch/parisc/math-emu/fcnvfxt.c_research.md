# Research: sources/linux/arch/parisc/math-emu/fcnvfxt.c

## Purpose
- Implements floating-point to signed fixed-point conversions with truncation semantics.
- Provides the truncating opcode variants for single/double sources and 32-bit/64-bit signed destinations.

## Important APIs/Data Structures
- Exposes `sgl_to_sgl_fcnvfxt`, `sgl_to_dbl_fcnvfxt`, `dbl_to_sgl_fcnvfxt`, and `dbl_to_dbl_fcnvfxt`.
- Uses the same signed extraction helpers as `fcnvfx.c`, especially `Int_from_*`, `Dint_from_*`, and `Dint_setone_sign`.
- Overflow checks preserve exact signed minimum integers while saturating true out-of-range results and raising invalid.

## Control Flow
- Each handler computes the unbiased exponent, checks for signed overflow, and then either converts the integer part directly or returns a saturated invalid result.
- Non-negative exponents convert by exposing the hidden bit, extracting the integer magnitude, applying the sign, and storing the truncated result with no rounding step.
- Negative exponents always truncate to zero and only signal inexact if any source payload bits were non-zero.
- Inexact handling is therefore much simpler than `fcnvfx.c`: the file only reports dropped fractional information and never adjusts the stored value because of the rounding mode.

## Dependencies
- Includes `float.h`, `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`.
- Reuses the signed fixed-point extraction helpers and inexact tests from the shared conversion header.

## Integration Points
- Acts as the truncating signed float-to-fixed backend in the emulator opcode matrix.
- Complements `fcnvfx.c` by separating truncating instruction semantics from rounding-sensitive instruction semantics.

## Risks
- As with the unsigned truncating file, the duplicated structure invites divergence from the rounded variant in overflow or invalid policy.
- Because the active rounding mode is intentionally ignored, dispatch errors between `fcnvfx` and `fcnvfxt` would produce valid-looking but wrong integer results.

## Test/Build Signals
- Build signal is successful compilation of the four truncating signed conversion handlers.
- Runtime confirmation comes from exact truncation behavior, correct invalid saturation, and inexact signaling only when fractional information is discarded.
- Regressions would show up as accidental rounding or incorrect handling of exact minimum integers near overflow boundaries.

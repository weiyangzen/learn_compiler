# Research: sources/linux/arch/parisc/math-emu/dfmpy.c

## Purpose
- Emulates double-precision floating-point multiplication for PA-RISC math traps.
- Implements special-value handling, mantissa multiplication, rounding, and final overflow/underflow result construction.

## Important APIs/Data Structures
- `dbl_fmpy(dbl_floating_point *srcptr1, dbl_floating_point *srcptr2, dbl_floating_point *dstptr, unsigned int *status)` is the file’s only API.
- Uses `opnd3p1/opnd3p2` as the multiplication accumulator and `guardbit`/`stickybit`/`inexact` to track discarded precision.
- Depends on `Twoword_add`, `Dbl_denormalize`, `Dbl_setoverflow`, and the normalization/bit-test macros from `dbl_float.h`.
- The result sign is carried in `resultp1` before the exponent/mantissa payload is filled in.

## Control Flow
- The function starts with NaN/infinity/zero classification, including invalid infinity-times-zero cases and signaling-NaN quieting.
- It computes the raw destination exponent as the sum of source exponents minus `DBL_BIAS`, then normalizes denormal inputs to restore hidden bits.
- The mantissa multiply loop processes four bits of one operand at a time: it right-shifts the accumulator, conditionally adds shifted versions of the other operand, and then advances through the multiplier bits.
- After the loop it normalizes the product into the hidden-bit position, extracts guard and sticky information, right-aligns the mantissa for storage, and rounds according to the active mode.
- Final code handles overflow and underflow similarly to division: trapped cases return exception codes, untrapped cases synthesize infinity/largest or denormal/signed-zero results and set flags appropriately.

## Dependencies
- Includes `float.h` and `dbl_float.h`.
- Uses shared macro helpers for normalization, carry propagation, rounding, and underflow/overflow policy.

## Integration Points
- Acts as the double multiply backend for the emulator dispatcher.
- Its flag and exception behavior must align with the rest of the arithmetic family so `decode_exc.c` can interpret results consistently.

## Risks
- The four-bits-at-a-time multiply loop is sensitive to bit numbering and shift widths; a small mistake would skew every product.
- Underflow flagging depends on the “is tiny after rounding” probe, which is duplicated conceptually across multiple files.
- The routine assumes unsigned partial products and manual sign handling remain synchronized; any later refactor would need to preserve that split.

## Test/Build Signals
- Build signal is clean compilation of the multiply handler with the legacy warning suppressions.
- Runtime confirmation comes from correct special-case behavior and accurate products near normalization boundaries.
- Regressions would appear as wrong low-order bits, incorrect infinity/zero synthesis, or inconsistent underflow flagging compared with divide/add.

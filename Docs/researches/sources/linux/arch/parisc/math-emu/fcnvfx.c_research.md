# Research: sources/linux/arch/parisc/math-emu/fcnvfx.c

## Purpose
- Implements floating-point to signed fixed-point conversions with rounding according to the current mode.
- Covers all four source/destination width combinations: single/double to 32-bit/64-bit signed integers.

## Important APIs/Data Structures
- Exposes `sgl_to_sgl_fcnvfx`, `sgl_to_dbl_fcnvfx`, `dbl_to_sgl_fcnvfx`, and `dbl_to_dbl_fcnvfx`.
- Uses `Int_from_*`, `Dint_from_*`, `Dint_increment`, `Dint_decrement`, and the inexact/roundbit/stickybit helpers from `cnv_float.h`.
- Overflow detection distinguishes the representable signed minimum integer from true invalid overflow, especially on the negative side.
- Local temporary copies (`temp`, `tempp1`, `tempp2`) are used so extracted mantissas can be rounded without destroying the original sign tests.

## Control Flow
- Each function computes the unbiased exponent and first checks whether the magnitude exceeds the signed target range.
- For in-range values with non-negative exponents, it extracts the integer mantissa, applies the source sign, and if fractional bits remain it rounds toward plus, minus, or nearest-even based on the active mode.
- For values with negative exponents, it starts from zero and uses the rounding mode to decide whether tiny magnitudes round to `+/-1` or remain zero.
- The 64-bit destination variants use two-word signed integer helpers and signed increment/decrement operations to keep carries and sign extension correct.
- After storing the converted result, each function either returns `INEXACTEXCEPTION` or sets the inexact flag when rounding discarded non-zero bits.

## Dependencies
- Includes `float.h`, `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`.
- Depends on signed fixed-point helper macros and the status/rounding infrastructure from the shared headers.

## Integration Points
- Supplies the signed float-to-fixed opcode handlers used by the emulator dispatcher.
- Its invalid and inexact return codes flow back through `decode_exc.c` like the other conversion families.

## Risks
- Signed overflow edge cases are subtle, especially preserving the exact minimum integer as valid while saturating other out-of-range values and raising invalid.
- The same policy is duplicated across four functions, so consistency bugs are easy to introduce.
- Rounding after sign application means tiny negative inputs and near-boundary values require careful branch behavior to avoid off-by-one signed results.

## Test/Build Signals
- Build signal is successful compilation of the four signed conversion handlers.
- Runtime confirmation comes from correct nearest/plus/minus rounding, proper minimum-integer handling, and correct invalid saturation on overflow.
- Regressions would appear around `INT_MIN`, `LLONG_MIN`, `-0.5`, `0.5`, and values just beyond the signed representable range.

# Research: sources/linux/arch/parisc/math-emu/fcnvfu.c

## Purpose
- Implements floating-point to unsigned fixed-point conversions with rounding according to the current mode.
- Covers single and double sources and 32-bit or 64-bit unsigned integer destinations.

## Important APIs/Data Structures
- Exposes four handlers: `sgl_to_sgl_fcnvfu`, `sgl_to_dbl_fcnvfu`, `dbl_to_sgl_fcnvfu`, and `dbl_to_dbl_fcnvfu`.
- Uses `cnv_float.h` helpers such as `Suint_from_*`, `Duint_from_*`, `Sgl_isone_roundbit`, `Dbl_isone_stickybit`, and unsigned increment/copy macros.
- Saturation results are explicit: positive overflow returns all ones, negative overflow or negative rounded values collapse to zero and raise invalid.
- `inexact` tracks whether discarded fractional bits require flagging or trap returns.

## Control Flow
- Each function begins by computing the unbiased source exponent and checking for overflow beyond the target unsigned range.
- Non-negative values with non-negative exponents convert by exposing the hidden bit, extracting the integer mantissa, and optionally rounding upward or to nearest-even when discarded bits are non-zero.
- Negative values or tiny-magnitude values go through separate paths: most produce zero, but some rounding modes can increment zero for small positive values or force invalid on negative inputs that cannot be represented unsigned.
- The 64-bit destination variants use `Duint_*` helpers to build and round two-word integers with carry propagation.
- All four functions finish by storing the result and either returning `INEXACTEXCEPTION` or setting the inexact flag when fractional bits were dropped.

## Dependencies
- Includes `float.h`, `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`.
- Depends heavily on shared fixed-point extraction macros and rounding predicates from the conversion header.

## Integration Points
- Supplies the unsigned float-to-fixed opcode backends for the emulator dispatcher.
- Shares invalid and inexact return conventions with the rest of the emulator, allowing `decode_exc.c` to translate them into user-visible exceptions.

## Risks
- Signedness edge cases are the main hazard: tiny negative inputs, negative values near zero under nearest rounding, and large positive saturation cases all take different invalid-result paths.
- The code duplicates the same policy across four width combinations, so fixes must stay synchronized.
- Overflow handling saturates and flags invalid instead of using a trap-specific helper, which is easy to misread if compared to arithmetic overflow behavior.

## Test/Build Signals
- Build signal is successful compilation of all four conversion handlers under the math-emu warning policy.
- Runtime confirmation comes from correct saturation, zeroing, and rounding on positive and negative boundary values.
- Regressions would show up as wrong unsigned results around `0`, `0.5`, maximum representable integers, or negative small-magnitude inputs.

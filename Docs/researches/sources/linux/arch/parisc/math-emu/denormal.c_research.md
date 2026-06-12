# Research: sources/linux/arch/parisc/math-emu/denormal.c

## Purpose
- Implements shared post-processing helpers that convert intermediate underflowed single and double results into architecturally correct denormal values.
- Applies final rounding after the lower-level `Sgl_denormalize`/`Dbl_denormalize` macros compute guard, sticky, and inexact state.

## Important APIs/Data Structures
- `sgl_denormalize(unsigned int *sgl_opnd, boolean *inexactflag, int rmode)` handles single-precision denormalization.
- `dbl_denormalize(unsigned int *dbl_opndp1, unsigned int *dbl_opndp2, boolean *inexactflag, int rmode)` does the same for double precision.
- Both functions depend on `Sgl_denormalize` and `Dbl_denormalize` macros from the float headers to perform the actual right-shift and guard/sticky extraction.
- Rounding decisions use the shared mode constants `ROUNDPLUS`, `ROUNDMINUS`, and `ROUNDNEAREST`.

## Control Flow
- Each function copies the operand words locally, derives the unbiased exponent from the encoded exponent minus the format wrap constant, and records the original sign.
- It seeds `stickybit` from the incoming `*inexactflag`, then invokes the format-specific denormalization macro to compute a shifted result plus `guardbit`, `stickybit`, and final `inexact`.
- If the result is inexact, it performs sign-aware rounding according to `rmode`; nearest-even uses `guardbit` plus the low mantissa bit to decide ties.
- Finally it restores the original sign bit, writes the denormalized words back through the pointers, and updates `*inexactflag`.

## Dependencies
- Includes `float.h`, `sgl_float.h`, `dbl_float.h`, `hppa.h`, and `<linux/kernel.h>`.
- Relies on macro helpers like `Sgl_exponent`, `Dbl_exponent`, `Sgl_increment`, `Dbl_increment`, and `Sgl_set_sign`/`Dbl_set_sign`.

## Integration Points
- Called from `decode_exc.c` when the hardware reports an underflow trap that should be completed in software rather than signaled directly.
- Encapsulates the final rounding policy shared across any caller that has an intermediate underflowed result plus inexact state.

## Risks
- The functions depend on incoming operands still containing the wrapped-underflow exponent encoding expected by the macros; calling them with a differently prepared value would mis-shift the mantissa.
- Rounding is done after a macro that already mutates the operand words, so the sign restoration and low-bit tests must stay in sync with the macro behavior.
- Any discrepancy between these helpers and the arithmetic files’ own underflow paths would create inconsistent denormal results depending on where the underflow originated.

## Test/Build Signals
- Build signals are straightforward compilation against the float macro headers.
- Runtime confirmation is correct denormal value reconstruction and inexact propagation in the trap-disabled underflow paths exercised through `decode_exc.c`.
- Regressions would appear as off-by-one denormal values, wrong signed zeros, or incorrect underflow/inexact flag combinations.

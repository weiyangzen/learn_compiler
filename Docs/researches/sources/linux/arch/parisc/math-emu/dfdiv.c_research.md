# Research: sources/linux/arch/parisc/math-emu/dfdiv.c

## Purpose
- Emulates double-precision floating-point division in software for trapped PA-RISC operations.
- Covers special-value handling, operand normalization, a non-restoring division loop, rounding, and overflow/underflow result policy.

## Important APIs/Data Structures
- `dbl_fdiv(dbl_floating_point *srcptr1, dbl_floating_point *srcptr2, dbl_floating_point *dstptr, unsigned int *status)` is the operation entry point.
- Uses `guardbit`, `stickybit`, and `inexact` locals to carry rounding metadata out of the quotient-generation loop.
- Depends on `Twoword_add`/`Twoword_subtract`, `Dbl_denormalize`, and the `Dbl_*` result-construction macros for exceptional outcomes.
- `resultp1/resultp2` carry the final sign and payload, while `opnd3p1/opnd3p2` hold the intermediate quotient mantissa.

## Control Flow
- The front half resolves NaNs, infinities, zero divisors, and zero dividends, returning NaNs, infinities, or zero immediately as required.
- It computes the destination exponent from the encoded source exponents, then normalizes denormal operands by restoring the hidden bit or left-shifting until normalized.
- The core mantissa division uses a non-restoring algorithm: subtract divisor from dividend, iteratively shift, set quotient bits in `opnd3`, and alternate add/subtract corrections depending on the partial remainder sign.
- After generating the quotient, it derives guard/sticky state from the leftover remainder, rounds the mantissa according to the active mode, and then checks overflow and underflow.
- Underflow with traps disabled denormalizes the result, optionally sets the underflow flag only when the rounded result is still tiny, and finally stores the exponent/mantissa pair.

## Dependencies
- Includes `float.h` and `dbl_float.h`.
- Relies on the macro layer for normalization, carry-propagating arithmetic, denormalization, and trap/flag inspection.

## Integration Points
- This is the double divide opcode handler that the math-emulation dispatcher uses for trapped division instructions.
- Shares overflow/inexact return conventions with the other arithmetic handlers so `decode_exc.c` can interpret exceptions uniformly.

## Risks
- The non-restoring divide loop is algorithmically dense; mistakes in remainder sign handling or bit placement would create large numerical errors.
- The file has duplicated underflow/rounding logic that must stay consistent with multiply and conversion handlers.
- Gross underflow/overflow trap-disabled paths rely on the shared macros to preserve the architecturally expected wrapped exponents and flags.

## Test/Build Signals
- Build signals are successful compilation with the legacy warning suppressions from the local Makefile.
- Runtime confirmation is correct quotient generation, division-by-zero signaling, and boundary behavior near denormal, overflow, and exact division cases.
- Regressions would show up as numerically unstable divides, wrong infinity/NaN results, or mismatched inexact and underflow flags.

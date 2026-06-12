# Research: sources/linux/arch/parisc/math-emu/dfrem.c

## Purpose
- Emulates the double-precision floating-point remainder operation.
- Produces an exact remainder with PA-RISC rounding-to-nearest quotient selection semantics and underflow handling for tiny exact results.

## Important APIs/Data Structures
- `dbl_frem(dbl_floating_point *srcptr1, dbl_floating_point *srcptr2, dbl_floating_point *dstptr, unsigned int *status)` is the entry point.
- Uses local exponent tracking (`opnd1_exponent`, `opnd2_exponent`, `dest_exponent`) and a `roundup` flag to decide tie behavior when the reduced remainder lands exactly at half the divisor.
- Relies on double-format macros for compare, subtract, normalize, sign inversion, and denormal right shifting.

## Control Flow
- The function first handles NaNs, infinities, and zero divisor cases. Infinity modulo finite and finite modulo zero are invalid; finite modulo infinity returns the first operand unchanged.
- It records the sign of the result from operand 1, normalizes denormal operands, and computes how many subtract-and-shift steps are needed from the exponent difference.
- If `|opnd1/opnd2| < 1`, it special-cases the “round quotient to 0 or 1” logic before entering the general loop.
- The general path repeatedly subtracts the divisor when possible and left-shifts the partial remainder until the quotient bits have been consumed; the last subtract records whether the quotient rounded upward.
- It then resolves whether the final remainder should keep or flip the dividend sign, normalizes the exact remainder, and only performs underflow handling because remainder results are otherwise exact.

## Dependencies
- Includes `float.h` and `dbl_float.h`.
- Depends on `Dbl_isnotlessthan`, `Dbl_isgreaterthan`, `Dbl_isequal`, `Dbl_rightshift_exponentmantissa`, and sign/exponent setters from the macro layer.

## Integration Points
- Provides the remainder opcode implementation that `fpudispatch` can invoke through the math emulator.
- Feeds exact-results semantics back into `decode_exc.c`, which only needs to interpret the underflow exception code when traps are enabled.

## Risks
- Quotient-rounding decisions around exactly half the divisor are subtle; the `roundup` flag and final sign inversion must stay aligned with PA-RISC remainder semantics.
- Because the code assumes the operation is exact apart from possible underflow, any hidden inexactness bug would not be surfaced through status flags.
- The exact-result underflow path still has to preserve signed zero and denormal boundaries correctly.

## Test/Build Signals
- Build signal is successful compilation of the remainder handler.
- Runtime confirmation is correct behavior for finite/infinite/zero special cases and correct sign selection on half-way remainder cases.
- Regressions would show up as wrong sign or magnitude for remainders near quotient ties, or unexpected inexact behavior in what should be exact paths.

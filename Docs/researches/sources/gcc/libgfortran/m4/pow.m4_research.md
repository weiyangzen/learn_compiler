# Research: sources/gcc/libgfortran/m4/pow.m4

## Purpose
- Generates support routines for the intrinsic power operator `**` with signed integer exponents.

## Important APIs/Data Structures
- Exports `pow_<rtype_code>_<atype_code>` and uses `rtype_name`/`atype_name` inferred by `iparm.m4`.
- Implements exponentiation by squaring with local variables `pow`, `x`, `n`, and unsigned mirror `u`.
- Handles negative exponents explicitly, including special cases for bases `1`, `-1`, and `0`.

## Control Flow
- Initializes the accumulator to one and uses the binary method to multiply in powers corresponding to set exponent bits.
- For negative exponents, it either returns exact special-case values or inverts the base before continuing.
- The loop terminates once the shifted exponent reaches zero.

## Dependencies
- Depends on `libgfortran.h` and m4-derived type metadata from `iparm.m4`.
- Emission is guarded by both base and exponent type-availability macros.

## Integration Points
- Provides low-level runtime helpers used by generated or frontend-lowered power operations for supported type pairs.
- Forms the signed-exponent counterpart to `powu.m4`.

## Risks
- Negative exponent handling for zero and non-unit integer-like bases is intentionally special-cased and can be easy to misread.
- Arithmetic overflow is not prevented; semantics rely on the underlying type behavior.

## Test/Build Signals
- Negative exponent edge cases and powers of `-1`, `0`, and `1` are the most revealing targeted tests.
- Build success depends on correct type pairing and symbol naming from `iparm.m4`.

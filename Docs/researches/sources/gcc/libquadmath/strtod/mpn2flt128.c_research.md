# Research: sources/gcc/libquadmath/strtod/mpn2flt128.c

## Purpose
Converts a normalized multiprecision mantissa plus binary exponent/sign into a concrete IEEE 754 `__float128` value.

## Important APIs/data structures
- `__float128 mpn_construct_float128(mp_srcptr frac_ptr, int expt, int sign)`
- `ieee854_float128` union from `quadmath-imp.h`
- GMP limb-size constants through `gmp-impl.h`

## Control flow
- Initializes an `ieee854_float128` union.
- Writes the sign bit and biased exponent.
- Packs mantissa limbs into the four 32-bit mantissa fields differently for 32-bit and 64-bit GMP limbs.
- Returns the union’s `value` field as the final `__float128`.

## Dependencies
- `config.h`
- `<float.h>`, `<math.h>`
- `../printf/gmp-impl.h`
- `ieee854_float128` and `IEEE854_FLOAT128_BIAS` via upstream includes

## Integration points
- Named as `MPN2FLOAT` by [`sources/gcc/libquadmath/strtod/strtoflt128.c`](../../../../../../sources/gcc/libquadmath/strtod/strtoflt128.c) and consumed by `strtod_l.c` through that template instantiation.
- Complements `mpn_extract_flt128` used by the formatting side.

## Risks
- Hard-codes mantissa packing by limb width; any unsupported limb size hits a compile-time error.
- Relies on the exact `ieee854_float128` field ordering from `quadmath-imp.h`.

## Test/build signals
- Decimal and hexadecimal parsing tests indirectly validate this packing function.
- Build-time limb-size selection (`BITS_PER_MP_LIMB`) is the key configuration signal.

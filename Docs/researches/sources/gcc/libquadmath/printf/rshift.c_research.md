# Research: sources/gcc/libquadmath/printf/rshift.c

## Purpose
Provides `mpn_rshift`, a GNU MP low-level right-shift primitive vendored into libquadmath for multiprecision formatting/parsing support.

## Important APIs/data structures
- `mp_limb_t mpn_rshift(mp_ptr wp, mp_srcptr up, mp_size_t usize, unsigned int cnt)`.
- Uses GMP limb types and constants from `gmp-impl.h`.

## Control flow
- Validates nonzero size/count in `DEBUG` builds.
- Computes complementary shift widths `sh_1` and `sh_2`.
- Iterates limb-by-limb, propagating high bits from the next source limb into the current destination limb.
- Returns the bits shifted out of the least-significant limb as the function result.

## Dependencies
- `config.h`
- `gmp-impl.h`

## Integration points
- Used by quadmath decimal formatting and string-to-float conversion to normalize limb arrays without depending on an external GMP library build.

## Risks
- Assumes caller obeys GMP overlap/shift preconditions.
- Off-by-one mistakes here would silently corrupt many high-level conversions because multiple callers depend on exact bit placement.

## Test/build signals
- No local tests; correctness is indirectly exercised by all code paths using multiprecision normalization in `printf_fp.c` and `strtod_l.c`.

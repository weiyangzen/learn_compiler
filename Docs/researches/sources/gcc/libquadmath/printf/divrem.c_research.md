# Research: sources/gcc/libquadmath/printf/divrem.c

## Purpose
This file implements `mpn_divrem`, a multi-precision natural-number division routine that produces both quotient limbs and an in-place remainder. It supports extra fractional quotient limbs for conversion code that needs continued division past the integer quotient.

## Important APIs/Data Structures
- `mp_limb_t mpn_divrem (mp_ptr qp, mp_size_t qextra_limbs, mp_ptr np, mp_size_t nsize, mp_srcptr dp, mp_size_t dsize)`.
- Specialized macros from `longlong.h` through `gmp-impl.h`:
  - `udiv_qrnnd`
  - `umul_ppmm`
  - `sub_ddmmss`
  - `add_ssaaaa`
- Supporting mpn primitives:
  - `mpn_cmp`
  - `mpn_sub_n`
  - `mpn_add_n`
  - `mpn_submul_1`
  - `MPN_COPY_DECR`

## Control Flow
1. Switch on divisor size:
   - `0`: intentionally divide by zero to preserve failure semantics.
   - `1`: run single-limb long division with optional extra quotient limbs.
   - `2`: use a hand-optimized two-limb quotient-estimation path.
   - default: use Knuth/GMP-style normalized multi-limb division.
2. In each nontrivial case:
   - detect whether the leading quotient limb is `1`;
   - iterate from most significant quotient position downward;
   - estimate `q`;
   - correct `q` if overestimated;
   - subtract `q * divisor` from the numerator window;
   - if subtraction underflowed, add the divisor back and decrement `q`.
3. Store the remainder back into `np` and return the leading quotient limb.

## Dependencies
- `<config.h>`
- `gmp-impl.h`
- several mpn primitives from this same subset

## Integration Points
- Core support for decimal conversion code that divides large limb vectors by powers of ten or related constants.
- `qextra_limbs` makes it directly useful for fraction-digit generation in formatting or parsing paths.

## Risks
- Precondition-sensitive: divisor must be normalized and sizes must satisfy the documented overlap and ordering constraints.
- The three code paths are algorithmically different, so changes require testing all divisor sizes, not only the general case.
- In-place remainder updates and optional quotient overlap are subtle and easy to break with pointer refactoring.

## Test/Build Signals
- Build signal: depends on the full mpn helper set and longlong arithmetic macros.
- Functional signal: test divisors of size `1`, `2`, and `>2`, quotient-correction cases, overlap-allowed layouts, and `qextra_limbs > 0`.
- Integration signal: floating-point decimal conversion tends to expose even small division bugs through wrong digits or nontermination.

# Research: sources/gcc/libquadmath/printf/mul_1.c

## Purpose
This file implements `mpn_mul_1`, the primitive that multiplies a limb vector by a single limb and stores the full low product while returning the final carry limb.

## Important APIs/Data Structures
- `mp_limb_t mpn_mul_1 (mp_ptr res_ptr, mp_srcptr s1_ptr, mp_size_t s1_size, mp_limb_t s2_limb)`.
- `umul_ppmm` for double-width product splitting.
- GMP limb types from `gmp-impl.h`.

## Control Flow
1. Convert the loop into negative indexing with `j = -s1_size`.
2. Offset pointers to compensate for the negative index.
3. Initialize `cy_limb = 0`.
4. For each source limb:
   - multiply by `s2_limb` into high/low parts;
   - add the running carry to the low half;
   - update carry from the low-half overflow plus the high half;
   - store the low half.
5. Return the final carry limb.

## Dependencies
- `<config.h>`
- `gmp-impl.h`

## Integration Points
- Used by `mul.c` and `mul_n.c` as the base multiply step before accumulation.
- Forms part of the hot path for schoolbook multiplication and therefore for decimal conversion.

## Risks
- Carry handling is the whole point of the routine; even a small reordering changes correctness.
- The negative-index idiom improves code generation but makes the loop harder to audit.
- Multiplication by `0` or `1` is not special-cased here; callers decide whether to bypass the routine for speed.

## Test/Build Signals
- Build signal: needs `umul_ppmm`.
- Functional signal: cover maximal limbs, zero carry, and repeated carry propagation across long vectors.
- Integration signal: if this routine fails, larger multiplication routines quickly produce obviously wrong decimal digits.

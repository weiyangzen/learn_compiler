# Research: sources/gcc/libquadmath/printf/lshift.c

## Purpose
This file implements `mpn_lshift`, a low-level left-shift of a limb vector by a bit count smaller than one limb, returning the bits shifted out of the most significant limb.

## Important APIs/Data Structures
- `mp_limb_t mpn_lshift (mp_ptr wp, mp_srcptr up, mp_size_t usize, unsigned int cnt)`.
- `BITS_PER_MP_LIMB` from `gmp-impl.h`.
- GMP limb pointer types.

## Control Flow
1. Optionally abort under `DEBUG` if `usize == 0` or `cnt == 0`.
2. Compute left- and right-shift amounts `sh_1` and `sh_2`.
3. Move destination pointer one limb ahead because the function writes shifted limbs with carry-in from the next lower limb.
4. Initialize from the most significant input limb, capturing the return value from the high bits shifted out.
5. Iterate downward across the remaining limbs, combining the previous limb’s low bits and current limb’s high bits.
6. Write the final lowest destination limb and return the shifted-out high bits.

## Dependencies
- `<config.h>`
- `gmp-impl.h`

## Integration Points
- Used by conversion code that needs normalization or alignment of mpn values.
- Works alongside the declared but externally provided `mpn_rshift`.

## Risks
- The overlap rule is directional: if writing over input, `wp` must be `>= up`. Reversing that assumption corrupts data.
- The incremented destination pointer and downward loop are easy to misread.
- Zero-shift handling is intentionally omitted in the main logic; callers must satisfy the preconditions.

## Test/Build Signals
- Build signal: minimal.
- Functional signal: test shifts by `1`, `BITS_PER_MP_LIMB - 1`, and values that propagate carries across many limbs.
- Integration signal: normalization steps in conversion code will expose incorrect carry-out or overlap handling.

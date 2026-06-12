# Research: sources/gcc/libquadmath/printf/addmul_1.c

## Purpose
This file implements `mpn_addmul_1`, a fused primitive that multiplies a limb vector by one limb, adds the product into an existing result vector, and returns the final carry limb.

## Important APIs/Data Structures
- `mp_limb_t mpn_addmul_1 (mp_ptr res_ptr, mp_srcptr s1_ptr, mp_size_t s1_size, mp_limb_t s2_limb)`.
- `umul_ppmm`: macro from `longlong.h` via `gmp-impl.h` for full-width limb multiplication into high/low halves.
- GMP-style limb pointer types from `gmp-impl.h`.

## Control Flow
1. Switch to negative indexing with `j = -s1_size`.
2. Offset pointers so indexed access climbs toward zero.
3. Initialize `cy_limb = 0`.
4. For each limb:
   - multiply `s1_ptr[j]` by `s2_limb` into `prod_high`/`prod_low`;
   - add the incoming carry into the low product and update carry;
   - add the current destination limb;
   - fold any addition carry back into `cy_limb`;
   - store the updated low limb.
5. Return the carry limb.

## Dependencies
- `<config.h>`
- `gmp-impl.h`
- low-level multiply macro support from `longlong.h`

## Integration Points
- Used by `mul.c` and `mul_n.c` as the core “multiply then accumulate” step of schoolbook multiplication.
- Also provides the arithmetic pattern that more complex mpn multiplication code relies on for correctness and carry propagation.

## Risks
- Any change to carry ordering breaks multi-limb multiplication silently.
- The code assumes the destination vector already contains the addend to be accumulated into; callers must initialize it correctly.
- Performance is important here because it is on a critical multiplication hot path.

## Test/Build Signals
- Build signal: `umul_ppmm` availability is essential.
- Functional signal: test multiplication by `0`, `1`, and maximal limbs, with and without destination carry chains.
- Integration signal: regressions surface quickly in `mpn_mul` and `impn_mul_n_basecase`.

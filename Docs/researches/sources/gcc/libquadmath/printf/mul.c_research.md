# Research: sources/gcc/libquadmath/printf/mul.c

## Purpose
This file implements `mpn_mul`, the general unequal-size natural-number multiplication routine for the local mpn subset. It uses schoolbook multiplication for small multipliers and recursive block multiplication for larger operands.

## Important APIs/Data Structures
- `mp_limb_t mpn_mul (mp_ptr prodp, mp_srcptr up, mp_size_t usize, mp_srcptr vp, mp_size_t vsize)`.
- Threshold macro `KARATSUBA_THRESHOLD` defaulting to `32`.
- Helper primitives:
  - `mpn_mul_1`
  - `mpn_addmul_1`
  - `mpn_add_n`
  - `mpn_add_1`
  - `MPN_MUL_N_RECURSE`
- Temporary workspace allocated with `alloca`.

## Control Flow
1. If `vsize < KARATSUBA_THRESHOLD`, use schoolbook multiplication:
   - initialize with multiplication by the first limb of `vp`;
   - for each remaining limb, accumulate `up * vp[i]` into the shifted product window;
   - special-case multiplier limbs `0` and `1`.
2. Otherwise:
   - multiply the first `vsize x vsize` block recursively;
   - advance through the remaining `up` blocks of length `vsize`, multiplying each block by `vp` and accumulating into the product;
   - if a final tail shorter than `vsize` remains, recurse by swapping operands and multiply that tail.
3. Return the most significant product limb.

## Dependencies
- `<config.h>`
- `gmp-impl.h`
- the rest of the local mpn multiplication/addition primitives

## Integration Points
- Core multiplication primitive for decimal conversion code.
- Uses `impn_mul_n` from `mul_n.c` via the recursion macro when operands are large enough.
- Depends on `gmp-impl.h` for the workspace and naming conventions.

## Risks
- Overlap between `prodp` and inputs is explicitly forbidden; callers must honor that.
- Tail handling after the block loop relies on the recursive call with swapped operands and smaller size; this is a subtle correctness point.
- Threshold tuning affects both performance and stack use because recursive paths use `alloca`.

## Test/Build Signals
- Build signal: requires the full local mpn primitive set.
- Functional signal: cover zero-size multiplier, `vsize` around the threshold, multiplier limbs `0` and `1`, and uneven operand lengths.
- Performance signal: large conversion workloads are sensitive to regressions in this path.

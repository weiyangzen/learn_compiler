# Research: sources/gcc/libquadmath/printf/mul_n.c

## Purpose
This file implements equal-size multiplication for the local mpn subset. It contains both the schoolbook base case (`impn_mul_n_basecase`) and the recursive Karatsuba-style routine (`impn_mul_n`) used for larger operands.

## Important APIs/Data Structures
- `void impn_mul_n_basecase (mp_ptr prodp, mp_srcptr up, mp_srcptr vp, mp_size_t size)`.
- `void impn_mul_n (mp_ptr prodp, mp_srcptr up, mp_srcptr vp, mp_size_t size, mp_ptr tspace)`.
- `KARATSUBA_THRESHOLD` with a minimum enforced value of `2`.
- Supporting primitives:
  - `mpn_mul_1`
  - `mpn_addmul_1`
  - `mpn_add_n`
  - `mpn_add_1`
  - `mpn_cmp`
  - `mpn_sub_n`
  - `MPN_COPY`, `MPN_ZERO`

## Control Flow
1. `impn_mul_n_basecase` performs standard schoolbook multiplication, special-casing multiplier limbs `0` and `1`.
2. `impn_mul_n` first checks whether `size` is odd:
   - recurse on the even `size - 1` prefix;
   - then add the contributions from the top limbs separately.
3. For even sizes, execute Karatsuba:
   - split operands into high and low halves;
   - recursively compute high product `U1 * V1`;
   - compute signed differences `(U1 - U0)` and `(V0 - V1)` to form the middle product;
   - recursively multiply those differences into temporary space;
   - recursively compute low product `U0 * V0`;
   - combine the three products with additions or subtractions depending on the sign flag.

## Dependencies
- `<config.h>`
- `gmp-impl.h`
- all local addition/subtraction/comparison primitives named above

## Integration Points
- Reached from `mpn_mul` through `MPN_MUL_N_RECURSE`.
- Provides the performance-critical large-operand path for conversion code that multiplies by large power-of-ten constants.
- Shares workspace through `tspace`, so callers must size temporary buffers according to this recursion scheme.

## Risks
- The odd-size prelude and the Karatsuba combination logic are both subtle; bugs may only appear for certain operand lengths.
- Temporary workspace reuse is dense and pointer-heavy, making overlap assumptions important.
- Sign handling for the middle product depends on `mpn_cmp` and `mpn_sub_n` staying correct.

## Test/Build Signals
- Build signal: sensitive to the full mpn helper surface declared in `gmp-impl.h`.
- Functional signal: test even and odd sizes around the threshold, equal operands, highly unbalanced high/low halves, and cases that force negative middle products.
- Performance signal: large decimal conversions are the practical benchmark for whether Karatsuba recursion is working correctly and profitably.

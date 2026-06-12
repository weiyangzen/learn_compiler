# Research: sources/gcc/libquadmath/printf/add_n.c

## Purpose
This file implements `mpn_add_n`, a low-level limb-vector addition primitive derived from GMP. It adds two equal-length multi-precision natural numbers and returns the final carry.

## Important APIs/Data Structures
- `mp_limb_t mpn_add_n (mp_ptr res_ptr, mp_srcptr s1_ptr, mp_srcptr s2_ptr, mp_size_t size)`.
- Core types from `gmp-impl.h`:
  - `mp_limb_t`
  - `mp_ptr`
  - `mp_srcptr`
  - `mp_size_t`
- The function processes arrays of limbs in least-significant-first order.

## Control Flow
1. Convert the loop to negative indexing by setting `j = -size`.
2. Offset source and destination pointers so `ptr[j]` addresses the original array elements.
3. Initialize carry `cy = 0`.
4. Loop from the least significant limb upward:
   - add the incoming carry to the second operand limb;
   - detect carry from that addition;
   - add the first operand limb;
   - combine carries and store the sum.
5. Return the final carry limb.

## Dependencies
- `<config.h>`
- `gmp-impl.h`

## Integration Points
- Used broadly across the local mpn subset, including multiplication accumulation and division correction paths.
- It is one of the foundational primitives that `mul.c`, `mul_n.c`, and `divrem.c` build on.

## Risks
- The negative-index loop idiom is efficient but non-obvious; careless refactoring can introduce off-by-one errors.
- Correctness assumes nonzero `size` as documented in the file header.
- This code is alias-tolerant for typical same-size vector addition, but callers still need to respect mpn conventions.

## Test/Build Signals
- Build signal: requires `gmp-impl.h` limb typedefs and macros.
- Functional signal: test carry propagation across all limbs, zero carry, and full-width all-ones inputs.
- Integration signal: multiplication and division routines in this subset will fail visibly if this primitive regresses.

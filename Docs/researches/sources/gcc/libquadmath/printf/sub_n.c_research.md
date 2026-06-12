# Research: sources/gcc/libquadmath/printf/sub_n.c

## Purpose
Implements `mpn_sub_n`, subtraction of two equal-length limb vectors for the vendored GMP subset used by libquadmath.

## Important APIs/data structures
- `mp_limb_t mpn_sub_n(mp_ptr res_ptr, mp_srcptr s1_ptr, mp_srcptr s2_ptr, mp_size_t size)`.
- Operates on GMP limb arrays and returns final borrow/carry.

## Control flow
- Re-biases pointers so the loop can run from negative indices to zero, mirroring classic GMP style.
- For each limb:
  - adds incoming borrow into the subtrahend,
  - subtracts from the minuend,
  - computes the next borrow from both operations,
  - stores the result limb.
- Returns the final borrow.

## Dependencies
- `config.h`
- `gmp-impl.h`

## Integration points
- Supports internal division/multiprecision arithmetic in quadmath parsing and formatting code.

## Risks
- The negative-index loop style is compact but harder to maintain than forward indexing.
- Any borrow propagation bug would affect decimal conversion edge cases far from this file.

## Test/build signals
- Validated only through higher-level MP arithmetic consumers; no standalone harness exists in this file.

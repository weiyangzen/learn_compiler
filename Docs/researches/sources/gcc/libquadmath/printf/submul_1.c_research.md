# Research: sources/gcc/libquadmath/printf/submul_1.c

## Purpose
Implements `mpn_submul_1`, the GMP primitive that subtracts a limb-vector times a single limb from another vector.

## Important APIs/data structures
- `mp_limb_t mpn_submul_1(mp_ptr res_ptr, mp_srcptr s1_ptr, mp_size_t s1_size, mp_limb_t s2_limb)`.
- Uses `umul_ppmm` and GMP limb types/macros from `gmp-impl.h`.

## Control flow
- Uses the same negative-index loop pattern as `sub_n.c`.
- For each source limb:
  - multiplies by `s2_limb` into high/low halves,
  - folds in the running carry,
  - subtracts the low half from the destination limb,
  - updates carry from multiplication overflow and subtraction borrow.
- Returns the final carry/high-limb adjustment.

## Dependencies
- `config.h`
- `gmp-impl.h`

## Integration points
- Used by the manual long-division path in [`sources/gcc/libquadmath/strtod/strtod_l.c`](../../../../../../sources/gcc/libquadmath/strtod/strtod_l.c).

## Risks
- This primitive is central to multi-limb division; arithmetic mistakes will only appear on larger decimal inputs, making regressions hard to localize.

## Test/build signals
- No direct tests here; correctness is implied by successful high-precision decimal-to-binary conversion paths.

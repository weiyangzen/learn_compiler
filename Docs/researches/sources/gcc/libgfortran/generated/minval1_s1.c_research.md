# Research: sources/gcc/libgfortran/generated/minval1_s1.c

## Purpose
Implements dimension-reducing `MINVAL` for `CHARACTER(KIND=1)` arrays. It exports `minval1_s1`, `mminval1_s1`, and `sminval1_s1`, each producing an array result whose rank is the source rank minus one.

## Important APIs/data structures
The file uses `gfc_array_s1` for both source and result, `gfc_array_l1` for masks, `index_type` for rank/extent/stride state, and `gfc_charlen_type` for string length. `compare_fcn` handles element comparison via `memcmp` or `memcmp_char4`. Return-shape management uses `GFC_DIMENSION_SET`, `xmallocarray`, and descriptor rank updates.

## Control flow
`minval1_s1` validates `pdim`, computes the reduced-rank descriptor walk by skipping the chosen dimension, allocates `retarray` if needed, and then iterates every output position. For each output cell it scans the reduced dimension using `delta`, chooses the lexicographically smallest string, and copies it into the destination; if the reduced extent is empty it fills the destination element with `255`. `mminval1_s1` adds mask traversal with `mdelta` and `mstride`, first searching for the first true element along the reduced dimension to seed the result and leaving the `255` fill when no true element exists. `sminval1_s1` either delegates or allocates/validates the output and fills every result element with `255` for a false scalar mask.

## Dependencies
Includes `libgfortran.h`, `<string.h>`, and `<assert.h>`. It is compiled only when `HAVE_GFC_UINTEGER_1 && HAVE_GFC_UINTEGER_1`.

## Integration points
These runtime helpers back lowered Fortran `MINVAL(array, dim=..., mask=...)` on kind-1 character arrays. The caller must supply a compatible result descriptor or allow the routine to allocate one.

## Risks
The file header says “Implementation of the MAXVAL intrinsic,” which is incorrect. Result-shape allocation and stride math are intricate because the code mixes descriptor strides with character lengths. Bounds checking is only enabled when `compile_options.bounds_check` is set, so unchecked descriptor corruption can propagate.

## Test/build signals
There are explicit dimension-validation errors, optional bounds checks, mask extent checks, and allocation through `xmallocarray`. Key tests are reductions over interior dimensions, false scalar masks, all-false array masks, and non-contiguous string sections.

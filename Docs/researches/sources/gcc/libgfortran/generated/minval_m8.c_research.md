# Research: sources/gcc/libgfortran/generated/minval_m8.c

## Purpose
Implements dimension-reducing `MINVAL` for the generated `m8` specialization using `gfc_array_m8` descriptors. It exports `minval_m8`, `mminval_m8`, and `sminval_m8`.

## Important APIs/data structures
The main data structures are `gfc_array_m8` for source/result arrays and `gfc_array_l1` for masks. The reducer uses descriptor rank/extent/stride macros, `GFC_DIMENSION_SET`, `xmallocarray`, `GFOR_POINTER_TO_L1`, and optional bounds helpers. Type defaults come from `GFC_UINTEGER_8_HUGE`, optional `GFC_UINTEGER_8_INFINITY`, and optional `GFC_UINTEGER_8_QUIET_NAN`.

## Control flow
`minval_m8` validates the dimension, derives the reduced-rank output shape, allocates or checks the destination, and reduces one source slice per output element. Empty reduced extents write `GFC_UINTEGER_8_HUGE`; otherwise the slice scan computes the minimum value, with optional comparable-seed logic when quiet-NaN support is enabled. `mminval_m8` adds array-mask traversal and returns `HUGE` if no selected element exists. `sminval_m8` either delegates or fills every output element with `GFC_UINTEGER_8_HUGE`.

## Dependencies
Depends on `libgfortran.h` and is compiled only when `HAVE_GFC_UINTEGER_8 && HAVE_GFC_UINTEGER_8`.

## Integration points
These exported routines serve the generated libgfortran runtime for `MINVAL` on the `m8` specialization and share the normal allocation and bounds-check integration points with the rest of the family.

## Risks
The file inherits the suspicious `HAVE_BACK_ARG` branch that references `back` without a local declaration. Optional quiet-NaN/infinity support changes extreme-case behavior across targets. Descriptor arithmetic after removing the reduction dimension is the central maintenance hazard.

## Test/build signals
The code contains explicit dimension validation, mask normalization, optional bounds checks, and scalar-mask false filling. Useful regression coverage includes empty reduced extents, all-false masks, and strided or transposed descriptors.

# Research: sources/gcc/libgfortran/generated/maxval_i1.c

## Purpose
Implements generated `MAXVAL` reductions along `DIM` for signed `INTEGER(1)` arrays, producing a reduced-rank `INTEGER(1)` result array.

## Important APIs/data structures
- Exported entry points: `maxval_i1`, `mmaxval_i1`, `smaxval_i1`.
- Source/result descriptors are `gfc_array_i1`; masks use `gfc_array_l1`.
- Sentinel initialization uses `-GFC_INTEGER_1_INFINITY` when available, otherwise `(-GFC_INTEGER_1_HUGE-1)`.
- The file contains generic-template conditionals for `GFC_INTEGER_1_QUIET_NAN` and `HAVE_BACK_ARG`, though this specialization does not define a `back` argument itself.

## Control flow
- `maxval_i1` validates `DIM`, computes the reduced shape, allocates the result descriptor if needed, and scans each slice to compute the maximum scalar value.
- `mmaxval_i1` adds mask traversal. If the mask selects nothing in a slice, the result falls back to the type sentinel rather than an arbitrary source element.
- `smaxval_i1` is the scalar-mask wrapper; when the scalar mask is false it still allocates/validates the result shape and fills every destination element with `(-GFC_INTEGER_1_HUGE-1)`.

## Dependencies
- `libgfortran.h` for descriptors, allocation, runtime errors, bounds helpers, and mask normalization.
- No additional C library headers are needed in this specialization.
- Build guard: `#if defined(HAVE_GFC_INTEGER_1) && defined(HAVE_GFC_INTEGER_1)`.

## Integration points
- Used by Fortran `MAXVAL` on integer(kind=1) arrays with a `DIM` argument.
- Matches the common libgfortran reduction ABI: descriptor-based array results plus array-mask and scalar-mask wrappers.

## Risks
- The generated template keeps dormant `HAVE_BACK_ARG` branches; they compile away here, but they show the code originates from a shared generator rather than a hand-written numeric path.
- Empty reduced dimensions and all-false masks map to the sentinel minimum value, which callers must treat as intrinsic-defined behavior.
- Manual extent/stride rewinding across ranks is error-prone if descriptors are malformed.

## Test/build signals
- No standalone tests are embedded in the file.
- Build inclusion depends on `INTEGER(1)` runtime support macros.
- Useful regression cases include empty dimensions, all-false masks, sentinel handling, and preallocated return descriptors with bounds checking enabled.

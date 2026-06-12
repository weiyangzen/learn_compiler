# Research: sources/gcc/libgfortran/generated/maxval_i2.c

## Purpose
Implements `MAXVAL` reductions along `DIM` for signed `INTEGER(2)` arrays.

## Important APIs/data structures
- Exported entry points: `maxval_i2`, `mmaxval_i2`, `smaxval_i2`.
- Source/result descriptors use `gfc_array_i2`; masks use `gfc_array_l1`.
- Slice traversal is driven by `count`, `extent`, `sstride`, `dstride`, and `mstride`.
- Minimum-result initialization uses `-GFC_INTEGER_2_INFINITY` if available, otherwise `(-GFC_INTEGER_2_HUGE-1)`.

## Control flow
- `maxval_i2` validates the requested reduction dimension, allocates the reduced-rank result if necessary, and computes the maximum value for each slice.
- `mmaxval_i2` applies the same logic with mask filtering and falls back to the sentinel minimum for slices with no selected elements.
- `smaxval_i2` handles scalar masks by delegating on true and by allocating/validating then filling the whole result with the sentinel minimum on false.

## Dependencies
- `libgfortran.h` for descriptor metadata, memory allocation, bounds checks, runtime errors, and logical-mask normalization.
- Build guard: `#if defined(HAVE_GFC_INTEGER_2) && defined(HAVE_GFC_INTEGER_2)`.

## Integration points
- Used by descriptor-based Fortran `MAXVAL` lowering for `INTEGER(2)` arrays.
- Shares the same generated template structure as the `i1`, `i4`, `i8`, and `i16` specializations.

## Risks
- Empty or fully masked-out slices produce the sentinel minimum, which must be accepted as the defined result.
- The generic template includes dormant `HAVE_BACK_ARG` support that does not activate in this file but can confuse casual readers.
- Manual multidimensional traversal depends on accurate descriptor strides and extents.

## Test/build signals
- No self-test code is present.
- The file compiles only when `INTEGER(2)` support is enabled.
- Regression signals should cover false scalar masks, all-false array masks, and caller-provided result descriptors with incorrect rank or extents.

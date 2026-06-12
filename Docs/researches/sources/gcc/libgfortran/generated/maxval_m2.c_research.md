# Research: sources/gcc/libgfortran/generated/maxval_m2.c

## Purpose
Implements `MAXVAL` reductions along `DIM` for unsigned `GFC_UINTEGER_2` arrays.

## Important APIs/data structures
- Exported entry points: `maxval_m2`, `mmaxval_m2`, `smaxval_m2`.
- Source/result descriptors are `gfc_array_m2`; masks are `gfc_array_l1`.
- Uses descriptor-derived extent and stride arrays to traverse reduced slices.
- Default result initialization is zero, with optional unsigned infinity support through macros.

## Control flow
- `maxval_m2` validates `DIM`, computes/allocates the reduced-rank result, and scans each slice for the largest unsigned value.
- `mmaxval_m2` filters that scan through an array mask and leaves the default zero result for empty selections.
- `smaxval_m2` implements scalar-mask false behavior by filling the whole reduced result with zeros after allocation/validation.

## Dependencies
- `libgfortran.h` for all descriptor, allocation, bounds, and mask operations.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_2) && defined(HAVE_GFC_UINTEGER_2)`.

## Integration points
- Used by Fortran `MAXVAL` lowering for this unsigned integer kind.
- Mirrors the generated control flow used across the other unsigned `maxval_m*` files.

## Risks
- Empty or fully masked slices produce zero, which is a valid in-range value.
- The generated template’s generic branches can obscure the otherwise simple unsigned-maximum behavior.
- Correct output depends on consistent descriptor rank, extents, and strides.

## Test/build signals
- No embedded tests are present.
- Build activation depends on unsigned kind-2 runtime support.
- Good regression cases include zero-only data, noncontiguous strides, and false scalar masks.

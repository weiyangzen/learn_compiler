# Research: sources/gcc/libgfortran/generated/maxval_i4.c

## Purpose
Implements dimension-reducing `MAXVAL` for signed `INTEGER(4)` arrays.

## Important APIs/data structures
- Exported entry points: `maxval_i4`, `mmaxval_i4`, `smaxval_i4`.
- Uses `gfc_array_i4` descriptors for source and result arrays.
- Mask support uses `gfc_array_l1` and `GFOR_POINTER_TO_L1`.
- Initializes each slice result to `-GFC_INTEGER_4_INFINITY` when available, otherwise `(-GFC_INTEGER_4_HUGE-1)`.

## Control flow
- `maxval_i4` validates `DIM`, computes the reduced output shape, allocates if `retarray` is null, and scans each slice for the maximum value.
- `mmaxval_i4` filters the scan through an array mask and returns the sentinel minimum where no element is selected.
- `smaxval_i4` implements scalar-mask behavior by delegating on true and sentinel-filling the full result shape on false.

## Dependencies
- `libgfortran.h` for descriptors, allocation, errors, bounds checks, and mask normalization.
- Build guard: `#if defined(HAVE_GFC_INTEGER_4) && defined(HAVE_GFC_INTEGER_4)`.

## Integration points
- This is the common runtime path for Fortran `MAXVAL` on default-width integers when a `DIM` argument is present.
- Symbol export follows the standard generated libgfortran intrinsic ABI.

## Risks
- Preallocated result descriptors must match the reduced-rank shape exactly or bounds checks will fail.
- Empty slices and false masks resolve to the sentinel minimum, which can look like ordinary data if callers are not careful.
- Shared-template conditional code for NaN/Infinity handling is more generic than plain integer arithmetic needs.

## Test/build signals
- No local tests are embedded.
- Build activation depends on `INTEGER(4)` support macros.
- Good coverage includes bounds-checked builds, all-false masks, and negative-valued input ranges near `HUGE`.

# Research: sources/gcc/libgfortran/generated/maxval_m1.c

## Purpose
Implements `MAXVAL` reductions along `DIM` for unsigned `GFC_UINTEGER_1` arrays carried in `gfc_array_m1`.

## Important APIs/data structures
- Exported entry points: `maxval_m1`, `mmaxval_m1`, `smaxval_m1`.
- Source/result descriptors use `gfc_array_m1`; masks use `gfc_array_l1`.
- Slice traversal uses the same descriptor-driven arrays as the signed integer variants.
- Initialization defaults to `0`, unless an unsigned infinity macro is defined.

## Control flow
- `maxval_m1` validates `DIM`, allocates or validates the reduced-rank output descriptor, and scans each slice for the largest unsigned value.
- `mmaxval_m1` applies an array mask and returns `0` for slices where no element is selected.
- `smaxval_m1` treats a false scalar mask as a request to allocate/validate the output shape and fill it with zeros.

## Dependencies
- `libgfortran.h` for descriptors, allocation, errors, bounds checks, and mask normalization.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_UINTEGER_1)`.

## Integration points
- Used by generated Fortran `MAXVAL` lowering for this unsigned runtime storage type.
- Shares the same ABI pattern as the signed integer `maxval_i*` helpers.

## Risks
- Zero is both a valid data value and the empty/all-false-mask fallback.
- The generic template still contains optional `QUIET_NAN` branches, which are unusual but possible in this generator framework.
- Manual slice traversal and pointer rewinds depend entirely on descriptor correctness.

## Test/build signals
- No local tests are present.
- Build inclusion depends on unsigned kind-1 support.
- Regression coverage should include zero-heavy inputs, all-false masks, and scalar false-mask zero fill.

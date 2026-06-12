# Research: sources/gcc/libgfortran/generated/maxval1_s1.c

## Purpose
Implements the dimension-reducing `MAXVAL` helper for `CHARACTER(kind=1)` arrays. It reduces along `DIM` and returns an output character array with one fewer dimension.

## Important APIs/data structures
- Exported entry points: `maxval1_s1`, `mmaxval1_s1`, `smaxval1_s1`.
- Source/result descriptors use `gfc_array_s1`; mask descriptors use `gfc_array_l1`.
- `compare_fcn` provides lexicographic comparison over `string_len`.
- Uses `count`, `extent`, `sstride`, `dstride`, and `mstride` arrays to flatten slice iteration and result writing.

## Control flow
- `maxval1_s1` validates `DIM`, asserts that result and source string lengths match, computes the reduced-rank output shape, allocates `retarray` if needed, and scans each slice to copy the maximal string into the destination.
- `mmaxval1_s1` adds mask normalization and seeds from the first true masked element in each slice; if no element is selected, the destination stays as an all-zero string.
- `smaxval1_s1` handles scalar masks. A false scalar mask still allocates/validates the destination array shape and zero-fills every output element.

## Dependencies
- `libgfortran.h` for descriptor inspection, allocation, bounds checking, and mask conversion.
- `<string.h>` and `<assert.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_UINTEGER_1)`.

## Integration points
- Used for Fortran `MAXVAL(array, dim=...)` on character-kind-1 arrays.
- Integrates with libgfortran descriptor conventions for allocatable or caller-supplied return arrays.

## Risks
- String order is based on runtime storage comparison rather than locale-sensitive text rules.
- Scalar false-mask behavior returns a shaped array of zero strings, not an absent value.
- Output allocation size multiplies by `string_len`, so descriptor and length mismatches would be costly.

## Test/build signals
- No local tests are included; this file relies on libgfortran intrinsic regression coverage.
- Build participation depends on kind-1 character support.
- Strong test signals are rank reduction, empty reduced dimensions, masked slices with no true entries, and scalar false masks.

# Research: sources/gcc/libgfortran/generated/maxval1_s4.c

## Purpose
Implements the dimension-reducing `MAXVAL` intrinsic for `CHARACTER(kind=4)` arrays, producing a reduced-rank character array result.

## Important APIs/data structures
- Exported entry points: `maxval1_s4`, `mmaxval1_s4`, `smaxval1_s4`.
- Source/result descriptors are `gfc_array_s4`; masks are `gfc_array_l1`.
- `compare_fcn` encapsulates the string comparison logic.
- Output allocation and traversal account for `string_len` in both source and destination strides.

## Control flow
- `maxval1_s4` validates `DIM`, computes the output descriptor shape, allocates result storage when `retarray->base_addr` is null, and copies the maximal string from each slice into the destination.
- `mmaxval1_s4` only considers masked entries and leaves zero-filled destination strings when a slice has no selected element.
- `smaxval1_s4` treats a false scalar mask as a shaped zero-fill operation rather than a simple early return.

## Dependencies
- `libgfortran.h` for descriptors, memory allocation, bounds checks, and mask helpers.
- `<string.h>` and `<assert.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_UINTEGER_4)`.

## Integration points
- Serves lowered Fortran `MAXVAL(..., DIM=...)` calls on kind-4 character arrays.
- Shares the same generated structure as the kind-1 variant, with only the storage type and feature macros changed.

## Risks
- Kind-4 character ordering is still based on raw runtime representation.
- The reduced-rank output shape must exactly match descriptor expectations or bounds checking will fail in checking builds.
- The mask path depends on normalized logical-byte access and correct extent matching.

## Test/build signals
- No self-contained tests are present.
- Built only when kind-4 character support is available.
- Regression coverage should include shape allocation, masked-empty slices, and scalar false-mask zero-fill semantics.

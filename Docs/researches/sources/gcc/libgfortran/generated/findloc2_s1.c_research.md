# Research: sources/gcc/libgfortran/generated/findloc2_s1.c

## Purpose
Implements the scalar-result `FINDLOC` path for one-dimensional `CHARACTER(KIND=1)` arrays. Unlike `findloc1_*`, this file does not reduce rank; it returns a single `index_type` position for the first or last matching element.

## Important APIs/Data Structures
- `findloc2_s1`, `mfindloc2_s1`, `sfindloc2_s1`.
- `gfc_array_s1` as the source descriptor and `gfc_array_l1` as the optional logical-array mask.
- Length parameters `len_array` and `len_value`.
- `compare_string`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFOR_POINTER_TO_L1`.

## Control Flow
The unmasked routine is a simple 1-D scan: it reads the extent of dimension 0, returns `0` immediately for empty arrays, computes the byte stride as `GFC_DESCRIPTOR_STRIDE(array,0) * len_array`, and scans either from the front or the back based on `back`. Each candidate element is compared with `compare_string`, and the first 1-based matching position is returned.

`mfindloc2_s1` adds logical-array masking by normalizing the mask base pointer to `GFC_LOGICAL_1`, computing a mask byte stride, and requiring both `*mbase` and string equality before returning an index. `sfindloc2_s1` is a thin wrapper that delegates to `findloc2_s1` when the scalar mask is absent or true and otherwise returns `0`.

## Dependencies
Depends on `libgfortran.h`, `HAVE_GFC_UINTEGER_1`, and the runtime helper `compare_string`. There is no allocation path because the result is scalar rather than an array descriptor.

## Integration Points
This file is used when the front end lowers a `FINDLOC` call on a rank-1 character array without a `DIM` reduction result. It complements the `findloc1_*` family by covering the scalar index-returning shape.

## Risks
All pointer arithmetic depends on the correctness of `len_array`. Since the code is a raw linear scan, nonstandard descriptor layouts or incorrect mask strides would misread memory. String comparison semantics again live in the helper routine rather than here.

## Test/Build Signals
The compile guard is `#ifdef HAVE_GFC_UINTEGER_1`. The three exported functions show how libgfortran exposes plain, array-masked, and scalar-masked scalar `FINDLOC` entry points for this character kind.

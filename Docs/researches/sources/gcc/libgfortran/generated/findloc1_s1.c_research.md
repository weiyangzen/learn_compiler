# Research: sources/gcc/libgfortran/generated/findloc1_s1.c

## Purpose
Implements rank-reducing `FINDLOC` for character data stored as `CHARACTER(KIND=1)` arrays. Unlike the numeric specializations, it searches fixed-length string elements using explicit character lengths for the array elements and the target value.

## Important APIs/Data Structures
- `findloc1_s1`, `mfindloc1_s1`, `sfindloc1_s1`.
- `gfc_array_s1` for the character array descriptor and `gfc_array_index_type` for the result descriptor.
- Length parameters `len_array` and `len_value`, which describe element width and searched string width.
- String comparison helper `compare_string`, plus the standard descriptor/runtime helpers from `libgfortran.h`.

## Control Flow
The overall traversal matches the numeric `findloc1_*` family: validate `DIM`, derive source extents/strides for the searched axis and remaining axes, allocate or validate the reduced result descriptor, then iterate over slices with `count[]`. The key difference is that all source pointer movement is multiplied by `len_array`, because each logical element is a fixed-length string. Within each slice the code calls `compare_string(len_array, src, len_value, value)` and records the first forward or backward 1-based match, otherwise `0`.

`mfindloc1_s1` adds logical-array masking while keeping the string-stride scaling intact. `sfindloc1_s1` either delegates to the unmasked routine or produces a same-shaped all-zero result when the scalar mask is false.

## Dependencies
Depends on `libgfortran.h`, `<assert.h>`, `HAVE_GFC_UINTEGER_1`, and the runtime helper `compare_string`. It also relies on the generic logical-mask normalization path through `GFOR_POINTER_TO_L1`.

## Integration Points
This file is the character-kind-1 branch of the `FINDLOC` runtime ABI. It is called when the front end lowers `FINDLOC` over character arrays with a `DIM` argument and optional mask/back operands.

## Risks
Correctness depends on consistent `len_array` and `len_value` propagation from callers; a wrong element width corrupts traversal immediately. String comparison semantics are delegated to `compare_string`, so blank-padding and length normalization behavior is external to this file. The mix of byte-level pointer arithmetic and multidimensional descriptor strides is denser here than in numeric variants.

## Test/Build Signals
The file is built only under `HAVE_GFC_UINTEGER_1`. Exported symbols expose it to the intrinsic ABI, and the bounds-check path validates return-array shape when runtime checking is enabled.

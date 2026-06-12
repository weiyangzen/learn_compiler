# Research: sources/gcc/libgfortran/generated/findloc1_i4.c

## Purpose
Specializes rank-reducing `FINDLOC` for `INTEGER(4)` arrays. The generated code returns an index array for each slice orthogonal to the searched dimension and supports `MASK` and `BACK`.

## Important APIs/Data Structures
- Exported functions: `findloc1_i4`, `mfindloc1_i4`, `sfindloc1_i4`.
- Source descriptor: `gfc_array_i4`; destination descriptor: `gfc_array_index_type`.
- Mask descriptor: `gfc_array_l1`, normalized through `GFOR_POINTER_TO_L1`.
- Key helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE/STRIDE_BYTES`, `GFC_DIMENSION_SET`, `runtime_error`, `xmallocarray`, `bounds_ifunction_return`.

## Control Flow
`findloc1_i4` turns `DIM` into a zero-based axis index, validates it, and computes the searched-axis length plus element stride. It compacts the remaining dimensions into `extent[]` and `sstride[]`, sets up or verifies the output descriptor, and loops over slices using a counter array. Each slice scan compares `*src == value`, moving forward or backward according to `back`, and stores the matching 1-based position or `0`.

`mfindloc1_i4` mirrors that traversal while reading a logical-array mask with independent byte strides. `sfindloc1_i4` uses the unmasked path when the scalar logical is true and otherwise zero-fills a correctly shaped result array.

## Dependencies
Depends on `libgfortran.h`, `<assert.h>`, and `HAVE_GFC_INTEGER_4`. All descriptor inspection, allocation, and diagnostics come from the shared runtime.

## Integration Points
This file is one member of the generated `findloc1_*` family. Code generated for Fortran `INTEGER(4)` `FINDLOC(..., DIM=...)` expressions reaches these entry points through the libgfortran ABI.

## Risks
Exact integer comparison is straightforward, but the slice iteration logic is dense and descriptor-driven, so off-by-one or stride mismatches would be subtle. The zero-fill path for scalar false masks is behaviorally important because the destination still needs correct shape metadata even though no search occurs.

## Test/Build Signals
Build inclusion is controlled by `#if defined (HAVE_GFC_INTEGER_4)`. Bounds-check instrumentation is present for destination validation, and `export_proto` marks each entry point as a callable runtime interface.

# Research: sources/gcc/libgfortran/generated/maxloc1_8_i4.c

## Purpose
This file provides the `INTEGER(4)` source specialization of the generated `MAXLOC` runtime, with `INTEGER(8)` return indices. It supports normal reductions plus the array-mask and scalar-mask forms used by Fortran `MAXLOC`.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_i4`, `mmaxloc1_8_i4`, `smaxloc1_8_i4`.
- Descriptors: `gfc_array_i4` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Metadata/allocation helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`.
- Runtime validation helpers: `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Local structures: per-dimension count/extent/stride arrays and scalar tracking variables for current maximum and current result index.

## Control Flow
- `maxloc1_8_i4` reduces one dimension at a time by computing the output descriptor shape, then iterating over every orthogonal slice.
- Inside each slice, it initializes `maxval` from a signed-integer minimum sentinel and updates the winning index when a larger value is found, or when an equal value is found and `back` is true.
- `mmaxloc1_8_i4` keeps the same core scan but skips masked-out elements and validates that mask and source extents match in bounds-checking configurations.
- `smaxloc1_8_i4` is the scalar-mask fast path: true or null scalar masks delegate to the plain reducer; false scalar masks allocate/validate the output shape and write zeros everywhere.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Enabled by `HAVE_GFC_INTEGER_4` and `HAVE_GFC_INTEGER_8`.
- Depends on libgfortran’s descriptor ABI and its runtime allocation, mask conversion, and diagnostic helpers.

## Integration Points
- Used by lowered Fortran `MAXLOC` calls on `INTEGER(4)` arrays when the result kind is `INTEGER(8)`.
- Works with both array masks and scalar masks through separate entry points instead of branching all cases in the front end.
- Shares ABI conventions with other libgfortran intrinsic helpers, including 1-based result indices and reduced-rank result descriptors.

## Risks
- Because result indices are 1-based and zero means “no location,” masked or empty reductions depend on callers understanding that contract.
- The algorithm assumes descriptor extents/strides are trustworthy after the explicit checks; malformed descriptors can still cause bad traversal.
- Generated-copy maintenance risk remains significant across all integer specializations.

## Test/Build Signals
- Exported runtime symbols are declared with `export_proto(...)`.
- Compile-time availability depends on the integer kind macros for both source and result types.
- Runtime checks cover dimension validity, return shape validation, and mask/source extent agreement; there is no local test harness.

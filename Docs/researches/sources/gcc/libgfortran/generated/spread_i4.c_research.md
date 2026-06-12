# Research: sources/gcc/libgfortran/generated/spread_i4.c

## Purpose
Implements the `SPREAD` intrinsic for `GFC_INTEGER_4` arrays and scalars. It creates a destination with one more dimension than the source and fills the inserted dimension with repeated 32-bit integer values.

## Important APIs/data structures
The file defines `spread_i4` and `spread_scalar_i4`, operating on `gfc_array_i4` descriptors and `GFC_INTEGER_4` scalar data. It uses descriptor rank/extent/stride macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and `compile_options.bounds_check`.

## Control flow
The array implementation validates the requested insertion point, computes or checks destination extents, and traverses the source descriptor with explicit counters. For each source element it writes `ncopies` duplicates separated by the inserted-dimension stride, while the scalar helper handles the rank-1 repeated-fill special case directly.

## Dependencies
Depends on `libgfortran.h` and `<string.h>` and is compiled only when `HAVE_GFC_INTEGER_4` is defined. It contains no custom helper functions beyond the array and scalar entry points.

## Integration points
This is the common 32-bit integer specialization in libgfortran’s generated `SPREAD` family. The front end can use it for lowered `SPREAD` calls on integer(kind=4) arrays or scalars.

## Risks
Most complexity sits in the explicit source/destination counter updates for noncontiguous arrays, which rely on correct stride metadata. Bounds-check diagnostics catch some extent mismatches, but disabled checks leave more responsibility with the caller-provided descriptor.

## Test/build signals
The file matches the standard generated template and has no obvious handwritten divergence. There are no local tests, so confidence depends on libgfortran runtime tests for integer(kind=4) `SPREAD`, especially around scalar-source lowering and inserted-dimension placement.

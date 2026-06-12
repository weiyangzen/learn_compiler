# Research: sources/gcc/libgfortran/generated/spread_i1.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_INTEGER_1` arrays and scalars. It expands the source by one dimension and repeats each 1-byte integer value across that inserted dimension.

## Important APIs/data structures
Defines `spread_i1` and `spread_scalar_i1`, using `gfc_array_i1` descriptors and `GFC_INTEGER_1` scalar input. The code uses descriptor rank/extent/stride macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and the bounds-check toggle in `compile_options`.

## Control flow
The array path validates the requested insertion dimension, computes the result descriptor shape, and either allocates the destination or checks it against expected extents. It then traverses the source with explicit multidimensional counters, writing `ncopies` duplicates per element at the inserted-dimension stride; the scalar path reduces to a validated rank-1 fill loop.

## Dependencies
Depends on `libgfortran.h` and `<string.h>`, and is compiled only when `HAVE_GFC_INTEGER_1` is present. No other local abstractions are added.

## Integration points
This file is the integer(kind=1) member of libgfortran’s generated `SPREAD` family. It serves lowered intrinsic calls where both array-source and scalar-source variants need 1-byte integer storage.

## Risks
Because the element type is small, the primary concerns are not arithmetic but descriptor correctness and dimension validation. The manual counter updates for noncontiguous arrays can still go wrong if caller-supplied extents or strides are inconsistent.

## Test/build signals
The implementation is template-generated and matches the family pattern. There are no in-file tests, so validation depends on guarded builds and Fortran regression tests for integer(kind=1) spread behavior, including zero-sized and scalar cases.

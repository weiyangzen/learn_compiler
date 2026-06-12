# Research: sources/gcc/libgfortran/generated/spread_r4.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_REAL_4` arrays and scalars. It creates a destination with one extra dimension and repeats each single-precision real source value across that new axis.

## Important APIs/data structures
Defines `spread_r4` and `spread_scalar_r4`, using `gfc_array_r4` descriptors and `GFC_REAL_4` scalar input. The implementation uses descriptor rank/extent/stride helpers, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and `compile_options.bounds_check`.

## Control flow
The array version validates the insertion dimension, computes destination metadata, and allocates or verifies the result descriptor. It then iterates over source elements with explicit counters and writes `ncopies` duplicates per element; the scalar version reduces to a rank-1 allocation/validation plus a repeated fill loop.

## Dependencies
Depends on `libgfortran.h` and `<string.h>` and is compiled only when `HAVE_GFC_REAL_4` is defined. No other file-local abstractions are used.

## Integration points
This is the single-precision real specialization in libgfortran’s generated `SPREAD` family. It services lowered Fortran `SPREAD` calls for real(kind=4) arrays and scalars.

## Risks
Preallocated destination descriptors can hide setup errors if bounds checking is disabled. The explicit multidimensional traversal for noncontiguous arrays is the main correctness-sensitive part of the implementation.

## Test/build signals
The structure is fully aligned with the generated spread family. There are no in-file tests, so meaningful confidence comes from successful guarded builds and regression tests for real(kind=4) spread behavior, including scalar-source handling.

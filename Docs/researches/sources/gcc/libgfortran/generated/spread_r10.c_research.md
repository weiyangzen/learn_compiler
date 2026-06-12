# Research: sources/gcc/libgfortran/generated/spread_r10.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_REAL_10` arrays and scalars. It expands the source rank by one and repeats each extended-precision real value across the inserted dimension.

## Important APIs/data structures
The file defines `spread_r10` and `spread_scalar_r10`, centered on `gfc_array_r10` descriptors and `GFC_REAL_10` scalar input. It uses descriptor rank/extent/stride accessors, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and `compile_options.bounds_check`.

## Control flow
The array version validates the destination rank and insertion dimension, allocates or verifies `ret`, and then iterates over the source descriptor with explicit per-dimension counters, writing `ncopies` duplicates at the inserted-dimension stride. The scalar version enforces a rank-1 destination and fills it by repeating the single real(kind=10) source value.

## Dependencies
Depends on `libgfortran.h` and `<string.h>`, and is built only when `HAVE_GFC_REAL_10` is defined. That compile guard makes platform support a meaningful part of its behavior surface.

## Integration points
This file is the real(kind=10) specialization in libgfortran’s generated `SPREAD` family. It is selected for lowered Fortran intrinsic calls targeting this real kind.

## Risks
Target support for `REAL(10)` is not universal, and noncontiguous traversal depends heavily on descriptor correctness. Large copy counts and preallocated destinations increase the value of runtime bounds checking during testing.

## Test/build signals
The code is template-generated and structurally aligned with other spread specializations. There are no local tests, so useful signals are successful guarded builds and regression tests for extended-precision array and scalar spreading.

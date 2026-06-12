# Research: sources/gcc/libgfortran/generated/shape_i8.c

## Purpose
Implements the `SHAPE` intrinsic specialization that produces `GFC_INTEGER_8` result values. It exposes an input array’s extents as a one-dimensional 64-bit integer vector.

## Important APIs/data structures
The exported symbol is `shape_8`, taking `gfc_array_i8 *ret` and `const array_t *array`. The code uses descriptor rank, extent, and stride macros, `GFC_DIMENSION_SET`, `xmallocarray`, and the destination descriptor fields defined by `libgfortran.h`.

## Control flow
The function reads the rank from the generic input descriptor, allocates the result vector on demand, and stops early if the destination extent is empty. It then copies each dimension extent into the output with the destination stride, translating nonpositive extents into zero values.

## Dependencies
Depends on `libgfortran.h` and is enabled only when `HAVE_GFC_INTEGER_8` is defined. No other headers or helper routines are required.

## Integration points
This file is the integer(kind=8) member of the generated `SHAPE` runtime family. GCC’s Fortran front end can use it whenever a lowered `SHAPE` intrinsic expects 64-bit integer results.

## Risks
The logic is straightforward, but it relies on a consistent preallocated destination descriptor when one is supplied. Because the routine is generic over the source array kind, descriptor corruption in the caller would surface here without kind-specific protection.

## Test/build signals
The implementation matches the family template and is low in local complexity. There are no in-file tests, so the relevant signals are successful guarded compilation and Fortran intrinsic regression tests for integer(kind=8) `SHAPE` results.

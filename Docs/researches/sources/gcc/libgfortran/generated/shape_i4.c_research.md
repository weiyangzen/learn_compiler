# Research: sources/gcc/libgfortran/generated/shape_i4.c

## Purpose
Implements the standard `SHAPE` intrinsic specialization that returns extents as `GFC_INTEGER_4`. It converts the rank and extents of a generic input array descriptor into a one-dimensional 32-bit integer result array.

## Important APIs/data structures
Exports `shape_4`, taking `gfc_array_i4 *ret` and `const array_t *array`. It depends on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, and `xmallocarray`, all provided by `libgfortran.h`.

## Control flow
The function obtains the input rank, allocates `ret` when its storage is absent, and returns if the destination vector has no positive extent. It then iterates across every dimension of the input descriptor and writes each extent, clamping negative extents to zero, at positions separated by the destination stride.

## Dependencies
The only dependency is `libgfortran.h`, and compilation is gated by `HAVE_GFC_INTEGER_4`. The source parameter uses the generic `array_t` descriptor type rather than a specific element-kind descriptor.

## Integration points
This is the common 32-bit integer `SHAPE` implementation used by lowered Fortran intrinsic calls. It sits at the boundary between generic runtime descriptors and a concrete integer result representation.

## Risks
There is no extra validation that a preallocated destination has exactly the right length, so misuse can surface through descriptor inconsistencies rather than tailored diagnostics. As with the other `SHAPE` variants, negative extents are silently normalized to zero.

## Test/build signals
The file is tiny, generated, and structurally uniform with the rest of the family. There are no dedicated tests in the source, so the main signals are successful libgfortran builds and intrinsic tests that compare `SHAPE` results against known ranks/extents.

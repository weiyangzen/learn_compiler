# Research: sources/gcc/libgfortran/generated/shape_i1.c

## Purpose
Implements the `SHAPE` intrinsic specialization that returns extents as `GFC_INTEGER_1` values. It extracts each dimension extent from an arbitrary input descriptor and writes the result vector into a one-dimensional destination descriptor.

## Important APIs/data structures
The exported entry point is `shape_1`, taking `gfc_array_i1 *ret` and `const array_t *array`. It uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, and `xmallocarray` from `libgfortran.h`.

## Control flow
The function reads the rank of the input descriptor, allocates the return vector when `ret->base_addr` is null, and returns early if the destination extent is less than one. It then iterates from dimension zero to `rank - 1`, writing each source extent or zero for nonpositive extents into the result using the destination stride.

## Dependencies
Depends only on `libgfortran.h` and is compiled behind `HAVE_GFC_INTEGER_1`. The input uses the generic `array_t` descriptor, so the source array element type is intentionally abstracted away.

## Integration points
This file is the 1-byte integer member of the generated `SHAPE` family that libgfortran exposes for lowered intrinsic calls. It bridges generic input descriptors to a concrete integer result kind.

## Risks
Because the output kind is one byte, very large extents could truncate if they exceed the representable range of `GFC_INTEGER_1`; the file itself does not add overflow handling. It also assumes the caller provided a destination descriptor with enough logical space when preallocated.

## Test/build signals
The implementation is minimal and template-driven, which reduces behavioral variance. There are no local tests, so expected coverage comes from intrinsic tests that request `SHAPE` results in integer(kind=1) form and from successful builds where `HAVE_GFC_INTEGER_1` is present.

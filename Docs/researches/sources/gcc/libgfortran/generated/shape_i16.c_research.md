# Research: sources/gcc/libgfortran/generated/shape_i16.c

## Purpose
Implements the `SHAPE` intrinsic specialization that materializes result extents as `GFC_INTEGER_16` values. It turns the rank/extents of an arbitrary source descriptor into a one-dimensional integer(kind=16) result vector.

## Important APIs/data structures
Exports `shape_16`, taking `gfc_array_i16 *ret` and `const array_t *array`. The implementation uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, `xmallocarray`, and the destination descriptor fields supplied by `libgfortran.h`.

## Control flow
The routine reads the input rank, allocates the result array when necessary, and exits early if the destination extent is empty. It then walks each source dimension, storing its extent into the output with destination stride handling and clamping negative extents to zero.

## Dependencies
The file depends only on `libgfortran.h` and is guarded by `HAVE_GFC_INTEGER_16`. As with the other `SHAPE` specializations, the source descriptor is generic rather than kind-specific.

## Integration points
This is the integer(kind=16) branch of libgfortran’s generated `SHAPE` intrinsic family. It is selected when the front end lowers a `SHAPE` call whose result kind needs 16-byte integers.

## Risks
Target availability is limited by `HAVE_GFC_INTEGER_16`. The function does not perform explicit bounds checking on a preallocated destination beyond consulting the first-dimension extent, so correctness still depends on a valid caller-supplied descriptor.

## Test/build signals
The code is short and closely aligned with the template used for the other result kinds. There are no embedded tests, so useful signals are guarded builds and regression coverage for `SHAPE` with large-rank inputs and integer(kind=16) results.

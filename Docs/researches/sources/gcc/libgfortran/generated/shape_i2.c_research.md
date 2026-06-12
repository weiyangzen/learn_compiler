# Research: sources/gcc/libgfortran/generated/shape_i2.c

## Purpose
Implements the `SHAPE` intrinsic specialization whose result elements are `GFC_INTEGER_2`. It returns the extents of an input array descriptor as a one-dimensional integer(kind=2) vector.

## Important APIs/data structures
The exported function is `shape_2`, operating on `gfc_array_i2 *ret` and `const array_t *array`. It relies on descriptor macros for rank, extent, and stride, uses `GFC_DIMENSION_SET` to initialize the result descriptor, and allocates via `xmallocarray`.

## Control flow
The implementation is linear: determine source rank, allocate the result vector if its base address is null, return immediately if the result extent is empty, then copy each source dimension’s extent into the destination using the destination stride. Any nonpositive source extent is recorded as zero.

## Dependencies
Depends on `libgfortran.h` and is compiled only when `HAVE_GFC_INTEGER_2` is set. The generic `array_t` input keeps the routine independent of the source element kind.

## Integration points
This file is one generated member of the libgfortran `SHAPE` family and is used when the intrinsic result kind is 2-byte integer. It plugs directly into the shared descriptor ABI used throughout the runtime.

## Risks
The small integer result kind can overflow for large extents, and the function does not attempt to detect or report that. Like the sibling files, it assumes any preallocated destination descriptor is already compatible with the expected shape vector.

## Test/build signals
The implementation is mechanically simple and matches the generated pattern of neighboring `SHAPE` files. There are no file-local tests, so confidence depends on successful guarded compilation and regression tests that request integer(kind=2) shape results.

# Research: sources/gcc/libgfortran/generated/in_unpack_i1.c
## Purpose
This generated helper implements `internal_unpack_1`, scattering packed `INTEGER(1)` data back into a destination array descriptor with arbitrary strides.

## Important APIs/data structures
The destination descriptor is `gfc_array_i1 *d` and the packed source type is `const GFC_INTEGER_1 *`. The implementation uses `index_type count[]`, `extent[]`, `stride[]`, `stride0`, and `dsize`, together with `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `memcpy`.

## Control flow
The function returns immediately if `src` is null or identical to `d->base_addr`. It scans the destination descriptor to determine whether a contiguous `memcpy` is valid, returning early for empty dimensions. If the destination is not dense, it performs an odometer-based scatter loop that advances the source linearly while stepping the destination pointer according to descriptor strides.

## Dependencies
The file includes `libgfortran.h` and `<string.h>`, and is compiled only when `HAVE_GFC_INTEGER_1` is defined. It depends on libgfortran descriptor machinery and libc memory-copy support.

## Integration points
`internal_unpack_1` is the counterpart to packed temporary generation for `INTEGER(1)` data. Runtime code can operate on a packed buffer and then use this helper to restore results into the original descriptor-backed storage.

## Risks
The helper does not attempt overlap-safe copying beyond exact base-pointer equality. Empty extents simply return. Because traversal is driven entirely by descriptor metadata, corrupted strides or extents can silently corrupt destination layout.

## Test/build signals
There are no tests in the source file. Build-time inclusion depends on `HAVE_GFC_INTEGER_1`, and successful compilation confirms support for the 1-byte integer kind.

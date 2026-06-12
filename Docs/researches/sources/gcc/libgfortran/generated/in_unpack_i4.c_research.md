# Research: sources/gcc/libgfortran/generated/in_unpack_i4.c
## Purpose
This generated helper implements `internal_unpack_4`, copying packed `INTEGER(4)` data back into a destination array descriptor that may have non-contiguous strides.

## Important APIs/data structures
The destination descriptor is `gfc_array_i4 *d` and the source type is `const GFC_INTEGER_4 *`. Traversal uses `index_type count[]`, `extent[]`, `stride[]`, `stride0`, and `dsize`, with descriptor helpers `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT`. The contiguous fast path uses `memcpy`.

## Control flow
The helper starts by returning if the source is null or already equals the destination base address. It then scans destination dimensions to identify empty arrays and to determine whether a dense bulk copy is valid. If the destination is contiguous it issues `memcpy`; otherwise it runs an odometer-style scatter loop that writes one source element per logical destination coordinate and updates the destination pointer according to descriptor strides.

## Dependencies
The file includes `libgfortran.h` and `<string.h>`, and it is built only when `HAVE_GFC_INTEGER_4` is defined. It depends on descriptor metadata from libgfortran and standard C library copying support.

## Integration points
`internal_unpack_4` is the inverse of the `INTEGER(4)` pack helper and is used by runtime subsystems that temporarily compute on packed buffers before restoring results to descriptor-based storage.

## Risks
Only exact source/destination pointer equality is treated as a no-op alias case. Incorrect descriptor extents or strides can silently corrupt output placement. Empty extents return early, so any desired initialization behavior must be handled elsewhere.

## Test/build signals
There are no embedded tests. The `HAVE_GFC_INTEGER_4` compile guard is the main signal that this specialization participates in the target build.

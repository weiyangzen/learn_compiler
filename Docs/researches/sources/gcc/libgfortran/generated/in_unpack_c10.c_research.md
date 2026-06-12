# Research: sources/gcc/libgfortran/generated/in_unpack_c10.c
## Purpose
This generated helper implements `internal_unpack_c10`, scattering a contiguous `COMPLEX(10)` source buffer back into the potentially strided layout described by a libgfortran array descriptor.

## Important APIs/data structures
The destination descriptor is `gfc_array_c10 *d` and the packed source type is `const GFC_COMPLEX_10 *src`. The function uses `index_type count[]`, `extent[]`, `stride[]`, `stride0`, and `dsize` to decide whether a bulk copy is possible and to drive descriptor traversal. Key helpers are `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `memcpy`.

## Control flow
The function immediately returns if `src` is null or already equal to `d->base_addr`. It computes destination extents and strides, returning early for empty dimensions, and treats `dsize` as a contiguous-layout detector by multiplying extents while each stride matches the expected packed stride. If the destination is contiguous it performs a single `memcpy`; otherwise it walks the destination descriptor with an odometer loop and assigns `*dest = *(src++)` until every logical element has been written.

## Dependencies
The file includes both `libgfortran.h` and `<string.h>`, and is compiled only under `HAVE_GFC_COMPLEX_10`. It depends on descriptor metadata and libc `memcpy`.

## Integration points
This helper is the inverse of the corresponding pack helper and is used when runtime code has produced or modified packed `COMPLEX(10)` data that must be written back into a descriptor-shaped destination array.

## Risks
The early alias check only covers exact base-pointer equality, not overlapping-but-distinct ranges. Empty extents cause a no-op return rather than zero-filling, so callers must already have correct empty-array semantics. Incorrect descriptor strides or extents would misplace writes because the helper performs no defensive validation.

## Test/build signals
No local tests are embedded in this file. Build-time inclusion depends on `HAVE_GFC_COMPLEX_10`, and successful compilation also verifies availability of the matching complex kind and `memcpy`.

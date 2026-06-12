# Research: sources/gcc/libgfortran/generated/in_unpack_r4.c
## Purpose
This generated helper implements `internal_unpack_r4`, copying packed `REAL(4)` data into a destination array descriptor with potentially non-contiguous strides.

## Important APIs/data structures
The destination descriptor is `gfc_array_r4 *d`, the source pointer is `const GFC_REAL_4 *src`, and the function tracks traversal through `index_type count[]`, `extent[]`, `stride[]`, `stride0`, and `dsize`. It relies on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `memcpy`.

## Control flow
The routine exits early if `src` is null or exactly matches `d->base_addr`. It then scans destination dimensions to detect empty arrays and to decide whether the destination is dense enough for a direct `memcpy`. If not, it writes elements individually through an odometer loop that advances `src` linearly and `dest` according to descriptor strides and counter rollover.

## Dependencies
The file includes `libgfortran.h` and `<string.h>`, and is compiled only when `HAVE_GFC_REAL_4` is available. It depends on the libgfortran descriptor ABI and standard library copying support.

## Integration points
`internal_unpack_r4` is the write-back side of the `REAL(4)` pack/unpack helper pair. Runtime paths that temporarily flatten arrays can use it to restore values to descriptor-managed storage.

## Risks
The fast-path alias check is exact-pointer only. Empty extents suppress all writes. Since the helper trusts descriptor metadata completely, malformed strides or extents can cause silent misplacement of values.

## Test/build signals
There are no embedded tests. The compile guard `HAVE_GFC_REAL_4` is the key build signal that this specialization is part of the runtime.

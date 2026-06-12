# Research: sources/gcc/libgfortran/generated/in_pack_i1.c
## Purpose
This generated helper implements `internal_pack_1`, which repacks `INTEGER(1)` arrays into contiguous storage when their descriptors are not already laid out densely.

## Important APIs/data structures
The descriptor type is `gfc_array_i1`, the returned element pointer is `GFC_INTEGER_1 *`, and iteration state uses `index_type` arrays for per-dimension counts, extents, and strides. The file depends on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, `xmallocarray`, and the `packed` flag that tracks whether a copy is needed.

## Control flow
The routine scans the descriptor dimensions to compute the total element count and compare actual strides against the expected packed layout. Empty dimensions or fully contiguous layouts cause an immediate return of `source->base_addr`. If a repack is necessary, it allocates `ssize` bytes of element storage and copies elements one at a time via an odometer loop that advances along `stride0` and rewinds through higher dimensions on rollover.

## Dependencies
The file includes `libgfortran.h` and is gated by `HAVE_GFC_INTEGER_1`. It relies on the standard descriptor ABI and allocator implementation from libgfortran.

## Integration points
`internal_pack_1` is the kind-specific implementation behind libgfortran operations that require packed `INTEGER(1)` data, such as argument marshalling or internal helper calls expecting contiguous memory.

## Risks
The return value may or may not own storage, so lifecycle handling belongs to the caller. Empty extents are treated as “already packed,” and the TODO comment notes that older stride-zero temporary detection is no longer available. Any mismatch between descriptor metadata and the actual buffer layout would lead to incorrect element ordering.

## Test/build signals
The file contains no dedicated tests. Its presence in a target build is controlled by `HAVE_GFC_INTEGER_1`, and successful compilation demonstrates support for the 1-byte integer kind in this runtime.

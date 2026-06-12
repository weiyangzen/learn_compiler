# Research: sources/gcc/libgfortran/generated/in_pack_i4.c
## Purpose
This file implements `internal_pack_4`, the `INTEGER(4)` repacking helper that turns a possibly strided descriptor into a contiguous buffer when needed.

## Important APIs/data structures
The primary inputs are `gfc_array_i4 *source` and the resulting `GFC_INTEGER_4 *`. It uses `index_type` arrays for `count`, `extent`, and `stride`, along with `stride0`, `ssize`, and a `packed` flag. Descriptor access relies on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and allocation uses `xmallocarray`.

## Control flow
The function scans descriptor dimensions, computing the total logical size and checking whether actual strides already match a dense layout. If the layout is already packed, or if an extent is non-positive, it returns `source->base_addr` unchanged. Otherwise it allocates a new buffer and copies data into it via an odometer traversal that simulates nested loops across all dimensions while reading from the source’s stride pattern.

## Dependencies
The file includes `libgfortran.h` and is compiled under `HAVE_GFC_INTEGER_4`. It depends on libgfortran’s descriptor conventions and allocator support.

## Integration points
This helper is used by runtime paths that need packed `INTEGER(4)` data while leaving the original descriptor untouched. It is the kind-specific implementation for the generic pack-helper pattern seen throughout generated libgfortran sources.

## Risks
The most important integration risk is ownership ambiguity: the returned pointer may be borrowed or newly allocated. The TODO comment about removed stride-zero handling shows that temporary detection is heuristic, not explicit. Mis-specified descriptor metadata would directly affect copy order and element coverage.

## Test/build signals
The source contains no dedicated tests. Availability is governed by `HAVE_GFC_INTEGER_4`, and successful compilation confirms that the target runtime supports the corresponding integer kind.

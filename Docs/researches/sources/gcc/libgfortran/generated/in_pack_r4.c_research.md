# Research: sources/gcc/libgfortran/generated/in_pack_r4.c
## Purpose
This file implements `internal_pack_r4`, the `REAL(4)` specialization of libgfortran’s helper for repacking arbitrary-stride descriptors into contiguous storage.

## Important APIs/data structures
The source descriptor is `gfc_array_r4`, the element pointer type is `GFC_REAL_4 *`, and traversal uses `index_type` arrays for `count`, `extent`, and `stride`. Descriptor helpers include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and allocation uses `xmallocarray`.

## Control flow
The function scans the descriptor to compute `ssize` and decide whether the layout is already packed. If so, or if an extent is non-positive, it returns `source->base_addr`. Otherwise it allocates a new buffer and copies the logical array in order using a single loop that advances through the first dimension and rewinds across higher dimensions when counters roll over.

## Dependencies
The file includes `libgfortran.h` and is gated by `HAVE_GFC_REAL_4`. It depends on libgfortran descriptor macros and memory allocation support.

## Integration points
`internal_pack_r4` is used by libgfortran paths that require contiguous `REAL(4)` data without mutating the original descriptor. It exposes the common repacking contract shared across the generated helper set.

## Risks
Callers need to handle the possibility that the return value aliases source storage. Zero-sized arrays bypass allocation and copying altogether. Because traversal is driven entirely by descriptor metadata, any stride or extent corruption would produce silent mispacking.

## Test/build signals
No tests are embedded here. Availability is controlled by `HAVE_GFC_REAL_4`, and successful compilation indicates support for the 4-byte real kind on the target.

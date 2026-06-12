# Research: sources/gcc/libgfortran/generated/in_unpack_c4.c
## Purpose
This generated helper implements `internal_unpack_c4`, scattering packed `COMPLEX(4)` data into the destination layout described by a libgfortran array descriptor.

## Important APIs/data structures
It takes a `gfc_array_c4 *d` and `const GFC_COMPLEX_4 *src`. Internal state includes `index_type count[]`, `extent[]`, `stride[]`, `stride0`, `dim`, and `dsize`, while descriptor metadata is read through `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT`. Contiguous write-back uses `memcpy`.

## Control flow
The routine first returns if there is nothing to copy or if the packed source already equals the destination base address. It then examines destination strides and extents: non-positive extents mean there is no work, while a dense layout yields a direct `memcpy`. For strided destinations, it performs an odometer traversal that writes one source element per logical array position and adjusts the destination pointer using descriptor strides as counters roll over.

## Dependencies
The file includes `libgfortran.h` and `<string.h>`, and is compiled only when `HAVE_GFC_COMPLEX_4` is defined. It depends on libgfortran’s descriptor ABI and libc copying primitives.

## Integration points
`internal_unpack_c4` is the write-back complement to packed temporary workflows for `COMPLEX(4)` arrays. It is used after runtime code has operated on a contiguous buffer but the final storage must respect the original descriptor layout.

## Risks
Only exact source/destination pointer equality bypasses copying, so overlapping storage is not explicitly handled. Empty-array cases simply return. The helper trusts descriptor metadata entirely, which makes incorrect strides or extents a direct corruption risk.

## Test/build signals
There are no direct tests in the file. Availability is governed by `HAVE_GFC_COMPLEX_4`, and compilation also depends on `<string.h>` and the matching descriptor type being present.

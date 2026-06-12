# Research: sources/gcc/libgfortran/generated/in_unpack_r17.c
## Purpose
This file implements `internal_unpack_r17`, the `REAL(17)` specialization for scattering packed data into descriptor-oriented destination storage.

## Important APIs/data structures
It operates on `gfc_array_r17 *d` and `const GFC_REAL_17 *src`. Descriptor traversal uses `index_type` arrays for counts, extents, and strides, while `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `memcpy` provide layout access and the dense-copy fast path.

## Control flow
The helper returns immediately on null input or exact aliasing with `d->base_addr`. It then computes whether the destination is contiguous by checking stride progression while accumulating `dsize`; empty extents terminate the function with no work. Dense destinations use `memcpy`, while strided destinations are populated by an odometer loop that writes elements one by one in logical array order.

## Dependencies
The file includes `libgfortran.h` and `<string.h>`, and it is compiled only under `HAVE_GFC_REAL_17`. It relies on libgfortran descriptor metadata and libc copy support.

## Integration points
`internal_unpack_r17` complements packed `REAL(17)` temporary workflows, allowing upstream runtime code to operate on contiguous buffers and then restore results to the original descriptor storage.

## Risks
The helper assumes exact pointer equality is the only no-copy alias case. Wrong extents or strides will directly misplace writes. Empty extents result in a no-op return, which callers must already account for.

## Test/build signals
The source contains no local tests. The `HAVE_GFC_REAL_17` compile guard is the main signal that this helper exists in a given build.

# Research: sources/gcc/libgfortran/generated/in_unpack_r10.c
## Purpose
This file implements `internal_unpack_r10`, the `REAL(10)` specialization for writing packed temporary data back into descriptor-based destination storage.

## Important APIs/data structures
The destination descriptor type is `gfc_array_r10` and the source pointer type is `const GFC_REAL_10 *`. Internal state uses `index_type count[]`, `extent[]`, `stride[]`, `stride0`, and `dsize`, while `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `memcpy` provide layout access and the fast path.

## Control flow
The function returns immediately if `src` is null or already equals `d->base_addr`. It then checks each destination dimension to identify empty arrays and to determine whether a packed `memcpy` is safe. Contiguous destinations take the bulk-copy path; strided destinations use an odometer traversal that writes one source element per logical destination position and updates the destination pointer according to descriptor strides.

## Dependencies
The implementation includes `libgfortran.h` and `<string.h>`, and is compiled only under `HAVE_GFC_REAL_10`. It depends on libgfortran descriptors and libc copy routines.

## Integration points
`internal_unpack_r10` complements `internal_pack_r10` and is used by runtime code paths that perform computation on dense `REAL(10)` buffers before restoring results to the original descriptor layout.

## Risks
Only exact aliasing is detected. Descriptor corruption would directly affect write placement because there is no local validation. Empty extents result in a silent no-op, so callers must already model the desired empty-array behavior.

## Test/build signals
There are no file-local tests. Build-time presence is determined by `HAVE_GFC_REAL_10`, which is the primary signal that this helper is available.

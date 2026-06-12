# Research: sources/gcc/libgfortran/generated/in_unpack_c17.c
## Purpose
This file implements `internal_unpack_c17`, the `COMPLEX(17)` specialization for unpacking contiguous temporary data back into a descriptor-defined array layout.

## Important APIs/data structures
The destination is a `gfc_array_c17 *`, the source is `const GFC_COMPLEX_17 *`, and traversal state uses `index_type count[]`, `extent[]`, `stride[]`, `stride0`, and `dsize`. Descriptor inspection is done with `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT`; dense copies use `memcpy`.

## Control flow
The helper exits early for null sources or exact aliasing with the destination base pointer. It computes whether the destination is contiguous by walking each dimension and accumulating `dsize`; any empty extent stops processing immediately. If a dense layout is detected, it uses `memcpy`, otherwise it performs an odometer-style scatter loop that increments `src` linearly while following descriptor strides for `dest`.

## Dependencies
The file includes `libgfortran.h` and `<string.h>` and is enabled only by `HAVE_GFC_COMPLEX_17`. It depends on the standard libgfortran descriptor ABI and libc memory-copy support.

## Integration points
This helper complements `internal_pack_c17` and is used wherever packed `COMPLEX(17)` results must be written back into arbitrary-stride descriptor storage.

## Risks
The alias test is narrow and does not reason about partial overlap. As with the rest of the family, descriptor corruption would directly affect element placement. Early returns on empty extents mean callers must not expect any initialization behavior from this helper.

## Test/build signals
No tests or assertions are embedded locally. The compile guard `HAVE_GFC_COMPLEX_17` is the primary build signal that this specialization exists.

# Research: sources/gcc/libgfortran/generated/in_unpack_i2.c
## Purpose
This file implements `internal_unpack_2`, the `INTEGER(2)` helper for scattering packed buffer contents back into descriptor-based destination storage.

## Important APIs/data structures
The key types are `gfc_array_i2 *d` and `const GFC_INTEGER_2 *src`. The function uses `index_type` arrays for counts, extents, and strides, with `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT` providing layout metadata. A contiguous destination uses `memcpy`.

## Control flow
The function first exits on null input or exact aliasing. It then computes `dsize` while checking whether each destination stride matches the expected dense layout; any non-positive extent returns immediately. If the destination is dense, the packed source is copied in one `memcpy`; otherwise the helper performs a multidimensional odometer walk that stores one source element per logical destination element.

## Dependencies
The file includes `libgfortran.h` and `<string.h>`, and is compiled only when `HAVE_GFC_INTEGER_2` is available. It depends on libgfortran’s descriptor macros and libc memory-copy support.

## Integration points
`internal_unpack_2` complements the `INTEGER(2)` packing helper and is used after runtime code has operated on a packed temporary buffer. It encapsulates destination-stride handling so higher layers can stay agnostic of descriptor traversal.

## Risks
The alias fast path is limited to exact base-pointer equality. Empty extents suppress all work, and incorrect stride metadata will misplace writes with no local error checking. There is also no special overlap-safe copy logic beyond the early return.

## Test/build signals
No test logic is embedded here. Build availability is governed by `HAVE_GFC_INTEGER_2`, which indicates whether this specialization exists on the target.

# Research: sources/gcc/libgfortran/generated/in_pack_i16.c
## Purpose
This file provides `internal_pack_16`, the `INTEGER(16)` repacking helper used when libgfortran needs a contiguous temporary view of a descriptor-backed array.

## Important APIs/data structures
It accepts a `gfc_array_i16 *source` and returns `GFC_INTEGER_16 *`. Internal iteration state is stored in `index_type count[]`, `extent[]`, `stride[]`, `stride0`, and `ssize`, with descriptor metadata accessed through `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT`. Temporary storage allocation uses `xmallocarray`.

## Control flow
The function computes the logical size while checking whether each stride matches the expected contiguous stride product. If all dimensions match or an extent is non-positive, it returns the original base pointer. Otherwise it allocates a `ssize`-element destination and performs a full descriptor walk using an odometer-style counter system, copying each logical element into contiguous output order.

## Dependencies
The implementation includes `libgfortran.h` and is compiled only when `HAVE_GFC_INTEGER_16` is defined. It depends on libgfortran’s descriptor ABI and allocation helpers.

## Integration points
This is the `INTEGER(16)` member of the `internal_pack_*` helper family used by runtime code that cannot consume arbitrary-stride descriptors directly. It shields higher-level callers from having to implement their own multidimensional copy logic.

## Risks
The dual “borrowed pointer or owned temporary” contract remains the main hazard for callers. The file trusts descriptor extents and strides completely, so malformed metadata can mis-copy data. The TODO about removed stride-zero temporary detection indicates that the packed heuristic may need revisiting if frontend descriptor conventions evolve.

## Test/build signals
No local tests are present. Build-time inclusion is controlled by `HAVE_GFC_INTEGER_16`, which is the main signal that this specialization is available on the target platform.

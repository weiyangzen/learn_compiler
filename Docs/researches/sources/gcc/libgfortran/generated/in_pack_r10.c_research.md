# Research: sources/gcc/libgfortran/generated/in_pack_r10.c
## Purpose
This generated helper implements `internal_pack_r10`, repacking `REAL(10)` arrays into contiguous temporary storage when descriptor strides are not already dense.

## Important APIs/data structures
The source descriptor type is `gfc_array_r10` and the return type is `GFC_REAL_10 *`. Iteration state lives in `index_type` arrays for counts, extents, and strides, while `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `xmallocarray` provide descriptor access and allocation.

## Control flow
The function first determines whether the source is already contiguous by comparing each stride against the running packed-size product while computing `ssize`. If an extent is non-positive or the layout is already packed, it returns `source->base_addr`. Otherwise it allocates a `ssize`-element destination and performs a full multidimensional walk with `count[]` rollover to emit each logical source element into contiguous order.

## Dependencies
The file includes `libgfortran.h` and is gated by `HAVE_GFC_REAL_10`. It depends on libgfortran’s descriptor ABI and allocator behavior.

## Integration points
`internal_pack_r10` is the `REAL(10)` specialization used wherever libgfortran needs a dense temporary view of a descriptor-backed array. It keeps descriptor-aware traversal localized to one helper.

## Risks
The caller must understand whether the returned pointer aliases original storage or owns a temporary allocation. The helper trusts descriptor metadata completely and does not validate shape consistency. The family-wide TODO about removed stride-zero temporary detection applies here too.

## Test/build signals
There are no embedded tests. Build inclusion depends on `HAVE_GFC_REAL_10`, and successful compilation indicates that this target supports the 10-byte real kind.

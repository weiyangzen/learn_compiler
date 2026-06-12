# Research: sources/gcc/libgfortran/generated/in_pack_r8.c
## Purpose
This generated helper implements `internal_pack_r8`, which repacks `REAL(8)` arrays into contiguous temporary storage when descriptor strides are not already dense.

## Important APIs/data structures
The function operates on `gfc_array_r8` and returns `GFC_REAL_8 *`. It uses `index_type count[]`, `extent[]`, `stride[]`, `stride0`, and `ssize` to track a multidimensional walk, with descriptor metadata supplied by `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT`. Allocation uses `xmallocarray`.

## Control flow
The code first checks whether the descriptor already represents a packed layout by comparing each stride with the expected contiguous stride product while computing total size. Empty dimensions and already-packed layouts both return `source->base_addr`. Otherwise it allocates destination storage and copies elements into it with an odometer loop that linearizes the descriptor’s logical element order.

## Dependencies
The file includes `libgfortran.h` and is compiled only under `HAVE_GFC_REAL_8`. It relies on libgfortran’s standard descriptor ABI and allocator.

## Integration points
`internal_pack_r8` is the `REAL(8)` member of the generic pack-helper family used by runtime routines that need a dense temporary representation. It lets higher-level code remain descriptor-based until packing is truly needed.

## Risks
The returned pointer may be borrowed or owned, so cleanup rules must come from the caller. The helper trusts descriptor metadata completely and does not guard against invalid strides. The TODO about removed stride-zero temporary detection means the packed heuristic reflects current frontend behavior rather than an explicit temporary flag.

## Test/build signals
There are no local tests in the file. Build-time inclusion depends on `HAVE_GFC_REAL_8`, which is the main signal that this helper exists for the current target.

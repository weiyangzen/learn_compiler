# Research: sources/gcc/libgfortran/generated/in_pack_i8.c
## Purpose
This generated helper provides `internal_pack_8`, repacking `INTEGER(8)` arrays into contiguous storage when their descriptors are not already densely laid out.

## Important APIs/data structures
The function takes `gfc_array_i8 *source` and returns a `GFC_INTEGER_8 *`. It uses `index_type` arrays for per-dimension counters, extents, and strides, plus `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `xmallocarray`. The `packed` variable records whether a repack can be skipped.

## Control flow
The routine computes the total logical size and compares actual strides with expected contiguous strides. Empty dimensions or already packed layouts return the original base address immediately. If repacking is needed, it allocates storage and copies every logical element into the destination using a compact odometer loop that advances and rewinds source pointers across dimensions until the whole array has been traversed.

## Dependencies
The file includes `libgfortran.h` and is only compiled when `HAVE_GFC_INTEGER_8` is defined. It depends on the descriptor and allocator machinery provided by libgfortran.

## Integration points
`internal_pack_8` feeds libgfortran subsystems that require a dense `INTEGER(8)` buffer. It integrates through the common helper contract used across generated `in_pack_*` files, letting higher-level code request packed storage without knowing the descriptor traversal details.

## Risks
A caller that assumes the return value always owns storage will mishandle the aliasing case. Empty extents short-circuit to the original base pointer, and no local validation guards against bogus descriptor metadata. The stride-based packed test may need adjustment if frontend descriptor conventions change again.

## Test/build signals
The file has no internal tests. Build-time presence is controlled by `HAVE_GFC_INTEGER_8`, which is the clearest signal that this specialization is active for a given target.

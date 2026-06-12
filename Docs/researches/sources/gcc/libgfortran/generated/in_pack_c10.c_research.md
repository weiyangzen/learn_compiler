# Research: sources/gcc/libgfortran/generated/in_pack_c10.c
## Purpose
This generated helper implements `internal_pack_c10`, which repacks a `COMPLEX(10)` descriptor into contiguous storage when a caller cannot operate directly on the descriptor’s existing stride layout.

## Important APIs/data structures
The source descriptor type is `gfc_array_c10`, and element storage uses `GFC_COMPLEX_10 *`. Iteration state is kept in `index_type count[]`, `extent[]`, and `stride[]`, while descriptor metadata comes from `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT`. Allocation is handled by `xmallocarray`, and the local `packed` flag records whether the descriptor is already contiguous.

## Control flow
The function computes rank, extents, strides, and the total logical element count `ssize`. If any extent is non-positive it stops scanning and later returns `source->base_addr`; if every stride matches the expected contiguous layout, it also returns `source->base_addr` directly. Otherwise it allocates a `ssize`-element buffer and copies elements into it using an odometer-style multidimensional walk that advances along `stride0` and backtracks through higher dimensions when a counter reaches its extent.

## Dependencies
The file includes `libgfortran.h` and is compiled only under `#if defined (HAVE_GFC_COMPLEX_10)`. It depends on libgfortran descriptor conventions and allocator support.

## Integration points
This helper is meant for libgfortran runtime paths that need packed temporary storage for `COMPLEX(10)` actual arguments or intermediate arrays. Callers must distinguish between the aliasing case where the original base pointer is returned and the ownership case where a new block was allocated.

## Risks
Ownership is implicit: callers that always free the result would break when the function returns `source->base_addr`. The TODO comment notes that older stride-zero temporary detection is gone, so classification depends entirely on current descriptor stride conventions. Empty arrays are treated as already packable, which pushes edge-case semantics to the caller.

## Test/build signals
The file has no embedded tests. Build coverage is signaled by `HAVE_GFC_COMPLEX_10`, and successful compilation confirms that the matching complex descriptor and element type are available in `libgfortran.h`.

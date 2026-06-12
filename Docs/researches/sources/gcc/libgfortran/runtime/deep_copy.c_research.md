# Research: sources/gcc/libgfortran/runtime/deep_copy.c

## Purpose
Supports deep copying of allocatable array components in derived types when elements may themselves contain nested allocatable components. The front end handles allocation shape; this helper performs the runtime traversal and per-element recursive copy callback.

## Important APIs/data structures
- `cfi_deep_copy_array(gfc_array_void *dest, gfc_array_void *src, void (*copy_element)(void *, void *))`: exported entry point.
- `descriptor_elem_size(gfc_array_void *desc)`: local helper that treats descriptor element size 0 as 1 byte to keep byte-stride math valid.
- Uses `gfc_array_void` descriptors plus arrays of `extent`, `src_stride_bytes`, `dest_stride_bytes`, and `count` indexed by dimension.

## Control flow
- The function first handles null descriptor pointers and allocation-state mismatches with early returns or `internal_error`.
- Scalar or rank-0 copies use a direct `memcpy`, then optionally invoke `copy_element` for recursive component handling.
- Ranked arrays preload extents and byte strides, abort immediately on any non-positive extent, then walk the source and destination descriptors in lockstep with a manual odometer loop.
- Each element is shallow-copied with `memcpy` and then optionally post-processed by `copy_element`.

## Dependencies
- Includes `libgfortran.h` and `<string.h>`.
- Depends on descriptor macros and `internal_error`.
- Assumes a compiler-generated `copy_element` callback that knows the element layout.

## Integration points
- Meant for CFI/descriptor-based array assignment paths involving derived types with allocatable members.
- Complements front-end generated allocation/deallocation code rather than replacing it.

## Risks
- Source and destination element sizes are computed independently, but the `memcpy` length uses the source size; descriptor mismatches would be dangerous.
- Returning immediately on any zero/non-positive extent means partially initialized destination shapes must already be semantically correct.
- The callback contract is implicit; a mismatched `copy_element` implementation can double-copy or corrupt nested state.

## Test/build signals
- The file is new relative to older libgfortran runtime code and should be covered by derived-type assignment tests with nested allocatables.
- Rank-0, empty-array, and allocation-state error paths are the critical edge cases.
- No compile-time conditionals appear, so feature gating likely happens at the caller/front-end level.

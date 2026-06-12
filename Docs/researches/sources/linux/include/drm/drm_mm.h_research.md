# Research: sources/linux/include/drm/drm_mm.h

## Purpose
`drm_mm.h` declares the DRM range allocator used for GPU memory and address-space management. It tracks allocated nodes and free holes with list and rb-tree indexes and provides allocation, reservation, removal, lookup, eviction-scan, and debug printing APIs.

## Important APIs/Data Structures
- `enum drm_mm_insert_mode` controls hole search and placement: best fit, low, high, eviction reuse, one-shot, highest, and lowest.
- `struct drm_mm_node` represents an allocated range with driver-private color, start, size, allocator pointer, list/rb-tree nodes, hole metadata, flags, and optional debug stack handle.
- `struct drm_mm` owns the allocator, optional `color_adjust` callback, hole stack, sentinel head node, interval tree, hole-size/address trees, and scan state.
- `struct drm_mm_scan` stores desired allocation parameters and hit range during eviction scanning.
- APIs include `drm_mm_reserve_node()`, `drm_mm_insert_node_in_range()`, `drm_mm_insert_node_generic()`, `drm_mm_insert_node()`, `drm_mm_remove_node()`, `drm_mm_init()`, `drm_mm_takedown()`, interval iteration, scan init/add/remove/color-evict, and `drm_mm_print()`.

## Control Flow
Drivers initialize an allocator with a base and size, then insert preallocated zeroed nodes or reserve explicit ranges. The allocator searches holes according to insert mode, applies alignment and optional color adjustments, then links the node into ordered node and hole structures. Removal reopens a hole. Eviction scanning temporarily marks candidate nodes to determine whether their removal would create a suitable hole; while scan lists are non-empty, other allocator operations are disallowed.

## Dependencies
The header uses Linux bug/build assertions, rb-trees, limits, mm types, lists, spinlocks, and optional stack depot for `CONFIG_DRM_DEBUG_MM`. It forward-declares `drm_printer`.

## Integration Points
This allocator is used by DRM memory managers and GPU address managers needing embedded nodes, color-based placement constraints, eviction scanning, and debug dumps. It is lower-level than `drm_gpuvm.h` and can back VRAM, aperture, or address-space suballocators.

## Risks
Nodes must be cleared before first use and must not be inspected beyond documented fields. Range iteration outside allocator bounds may walk the sentinel and can continue indefinitely. Non-safe iterators are not removal-safe. Eviction scan mode forbids unrelated allocator operations until the scan list is empty. Color adjustments must preserve valid start/end bounds.

## Test/Build Signals
`CONFIG_DRM_DEBUG_MM` changes `DRM_MM_BUG_ON()` into runtime `BUG_ON()` and adds stack tracking. Tests should cover each insertion mode, alignment and color adjustment, explicit reservation collisions, removal and hole coalescing, interval lookup, invalid out-of-range iteration safeguards, eviction scan add/remove behavior, and clean/takedown checks.

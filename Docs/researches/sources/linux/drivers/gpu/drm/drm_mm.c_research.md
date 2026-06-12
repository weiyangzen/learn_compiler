# Research: sources/linux/drivers/gpu/drm/drm_mm.c

## Purpose

This file implements DRM's generic range allocator. It manages address ranges such as GPU virtual address spaces or stolen/framebuffer memory using caller-owned `drm_mm_node` objects, supports exact reservations, aligned and range-limited insertion, color-based placement adjustment, eviction scanning, interval lookup, and debug printing.

## Important APIs/Data Structures

- `struct drm_mm` is the allocator root. It owns the sentinel `head_node`, allocated-node interval tree, hole indexes, hole stack, optional `color_adjust` callback, and scan-active counter.
- `struct drm_mm_node` represents an allocated range and also stores metadata for holes that follow a node. The allocator never allocates these nodes itself.
- Three tree/list views are maintained: an interval tree for allocated nodes, `holes_size` for best-fit style search, `holes_addr` for address-ordered low/high search, and `hole_stack` for recent-hole eviction placement.
- Public allocation APIs include `drm_mm_init()`, `drm_mm_takedown()`, `drm_mm_reserve_node()`, `drm_mm_insert_node_in_range()`, and `drm_mm_remove_node()`.
- Eviction-scanning APIs include `drm_mm_scan_init_with_range()`, `drm_mm_scan_add_block()`, `drm_mm_scan_remove_block()`, and `drm_mm_scan_color_evict()`.
- Debug and query APIs include `__drm_mm_interval_first()` and `drm_mm_print()`.

## Control Flow

- `drm_mm_init()` initializes all lists and trees, creates a sentinel head node whose arithmetic represents the managed range, and adds the initial full-range hole after the head node.
- Holes are tracked as metadata on the node before the free range. `add_hole()` computes the free span after a node and inserts that node into the size tree, address tree, and hole stack. `rm_hole()` removes those views and clears hole metadata.
- `drm_mm_reserve_node()` inserts a caller-preconfigured range. It finds the containing hole, applies `color_adjust` if present, verifies that the requested range fits, inserts into the allocated interval tree and node list, then splits the original hole before and after the reserved node.
- `drm_mm_insert_node_in_range()` searches holes by the requested insertion mode, clips each candidate by color adjustment and caller range, applies alignment, inserts the node on success, and updates hole indexes around the inserted range.
- `drm_mm_remove_node()` removes an allocated node from the interval tree and list, removes adjacent hole metadata, then merges the freed range into the previous node's following hole.
- The scan API temporarily removes candidate nodes from the list without fully destroying their metadata, tests whether the enlarged hole can satisfy the requested allocation, records the target hit range, and requires callers to restore nodes in the exact reverse order.
- `drm_mm_takedown()` warns when the allocator is not clean and, with `CONFIG_DRM_DEBUG_MM`, prints insertion stack traces for leaked nodes.

## Dependencies

- Linux rbtree and interval-tree helpers provide the core ordered indexes.
- Linux list helpers maintain the allocated-node order and hole stack.
- DRM logging and printer APIs provide allocator dump and leak reporting output.
- Optional `CONFIG_DRM_DEBUG_MM` support depends on stack trace and stack depot APIs to remember allocation call sites.
- Callers must supply their own locking; the file explicitly does not make allocator operations thread-safe.

## Integration Points

- DRM drivers use this allocator for address-space and aperture-like resources where the node object is embedded in driver-owned memory objects.
- Firmware takeover and exact placement integrate through `drm_mm_reserve_node()`, which can insert known pre-existing ranges after allocator initialization.
- Driver-specific cache-domain or guard-page rules integrate through `mm->color_adjust`, which can shrink usable holes depending on neighboring allocation color.
- Evicting memory managers integrate through the scan API by walking their own LRU order, adding candidate nodes, restoring scan state, and then evicting the nodes reported as overlapping the target range.
- Debugfs or driver diagnostics can call `drm_mm_print()` with a DRM printer to expose used and free ranges.

## Risks

- There is no internal synchronization. Concurrent insert, remove, reserve, scan, or print operations require external locks from the caller.
- The scan API is fragile by design: nodes must be removed in the exact reverse order of addition, and no other allocator operations may run while the scan roster is active.
- Range arithmetic uses unsigned 64-bit boundaries and explicitly rejects wraparound in reservation/init paths; new callers must preserve those checks.
- Hole metadata is stored on allocated nodes, so corrupting `node_list` order or failing to update holes can poison multiple indexes at once.
- Color adjustment can require eviction of neighboring nodes outside the originally selected scan set, so callers must use `drm_mm_scan_color_evict()` when colors are active.
- `drm_mm_takedown()` only warns about leaks; it does not forcibly clean up caller-owned nodes.

## Test/Build Signals

- Compile coverage comes from exported allocator and scan symbols used by DRM drivers.
- Unit or KUnit-style checks should cover exact reservation, low/high/best/evict insertion modes, power-of-two and non-power-of-two alignment, range clipping, and full allocator cleanup.
- Scan tests should verify forward add/reverse remove ordering, selected eviction overlap, and color-adjust extra-eviction behavior.
- Debug builds with `CONFIG_DRM_DEBUG_MM` should produce stack traces for leaked nodes during takedown.
- `drm_mm_print()` output is a useful runtime sanity signal because total used plus total free should match the initialized range.

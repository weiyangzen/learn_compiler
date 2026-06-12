# Research: sources/linux/drivers/vhost/iotlb.c

## Purpose
This file implements the generic vhost software IOTLB range store. It tracks IOVA-to-address mappings for vhost and vringh users with interval-tree lookup and FIFO retirement support.

## Important APIs/data structures
The implementation operates on `struct vhost_iotlb` and `struct vhost_iotlb_map` from `linux/vhost_iotlb.h`. It uses `INTERVAL_TREE_DEFINE()` to generate cached rb-tree helpers over map `start` and `last` fields. Exported APIs include `vhost_iotlb_map_free()`, `vhost_iotlb_add_range_ctx()`, `vhost_iotlb_add_range()`, `vhost_iotlb_del_range()`, `vhost_iotlb_init()`, `vhost_iotlb_alloc()`, `vhost_iotlb_reset()`, `vhost_iotlb_free()`, `vhost_iotlb_itree_first()`, and `vhost_iotlb_itree_next()`.

## Control flow
Initialization sets an empty cached rb-root, entry limit, flags, count, and FIFO list. Adding a range rejects `last < start`, splits the full `[0, ULONG_MAX]` range to avoid size overflow, optionally retires the oldest entry when the limit is reached with `VHOST_IOTLB_FLAG_RETIRE`, allocates a map, fills address/permission/opaque fields, inserts into the interval tree, and appends to the list. Deleting a range repeatedly finds the first overlapping map and frees it. Reset deletes the full address space; free resets and releases the IOTLB object.

## Dependencies
The file depends on slab allocation, module support, `linux/vhost_iotlb.h`, list helpers, and the Linux interval tree macro infrastructure.

## Integration points
Vhost backends and vringh code use the exported symbols to maintain software IOTLB mappings received from userspace or device configuration. The optional opaque pointer lets callers associate backend-specific context with mappings.

## Risks
Callers must provide external synchronization; this file does not lock the IOTLB. The full-range split is necessary to avoid `last - start + 1` overflow, so changes to size handling need care. Retirement removes the oldest list entry when the map limit is reached, which may surprise callers that expect strict failure on capacity. Overlap deletion removes whole overlapping maps rather than trimming partial ranges.

## Test/build signals
Build requires `CONFIG_VHOST_IOTLB`. Runtime or unit-style signals include successful add/find/delete of overlapping intervals, correct split behavior for `[0, ULONG_MAX]`, FIFO retirement when limits are reached with retire flag, and `nmaps` returning to zero after reset/free.

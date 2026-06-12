# Research: sources/linux/drivers/gpu/drm/xe/xe_range_fence.c

## Purpose
Implements interval-tree tracking for address ranges protected by DMA fences, allowing conflicts to be queried until the associated fence signals.

## Important APIs/Data Structures
- `xe_range_fence_insert()` inserts an address interval associated with a `dma_fence`.
- `xe_range_fence_tree_first()` and `xe_range_fence_tree_next()` iterate overlaps.
- `xe_range_fence_tree_init()` and `xe_range_fence_tree_fini()` manage tree lifecycle.
- `xe_range_fence_kfree_ops` provides default kfree cleanup.

## Control Flow
Insertion first cleans completed fences, skips already signaled fences, stores range metadata, takes a fence reference, and registers a callback. The callback only appends to a lockless list; actual interval-tree removal and freeing are deferred to cleanup. Finalization removes callbacks where possible, queues entries that raced with signaling, and loops cleanup until the tree is empty.

## Dependencies
Uses Linux DMA fences, interval tree macros, rbtree, lockless lists, slab allocation, and `xe_macros.h` warnings.

## Integration Points
Designed as a generic Xe helper for components that need address conflict tracking by range and fence lifetime.

## Risks
The implementation assumes callers provide external synchronization for tree mutation/iteration. Callback removal can race with signaling, requiring the deferred cleanup loop. Off-by-one range semantics use inclusive `last` values.

## Test/Build Signals
Build coverage verifies interval-tree macro generation. Runtime validation should insert overlapping and non-overlapping fences, signal them, and ensure queries stop reporting completed ranges.

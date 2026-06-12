# Research: sources/linux/drivers/gpu/drm/i915/i915_syncmap.c

## Purpose
`i915_syncmap.c` implements a compact radix-tree-like cache that maps DMA fence context IDs to the latest seqno already synchronized. It lets i915 omit redundant waits between timelines.

## Important APIs/data structures
The exported API is `i915_syncmap_init()`, `i915_syncmap_is_later()`, `i915_syncmap_set()`, and `i915_syncmap_free()`. The private `struct i915_syncmap` stores a prefix, height, bitmap, parent pointer, and flexible array of either child pointers or leaf seqnos. `KSYNCMAP` controls radix fanout via `SHIFT` and `MASK`.

## Control flow
Lookups start from the cached most-recent leaf pointer, climb to a common parent if needed, descend to the target leaf, and test the bitmap plus wrap-safe seqno comparison. Setting either updates the cached leaf or allocates leaves/branch joins as needed when prefixes diverge. Freeing climbs to the true root and recursively releases populated bitmap children.

## Dependencies
It depends on Linux slab allocation, i915 `GEM_BUG_ON()`, and selftest inclusion. The public header provides the opaque type.

## Integration points
Timeline synchronization in `i915_request.c` uses syncmaps to squash repeated fence waits and record latest synchronized fence contexts.

## Risks
The root pointer is intentionally a cache of the last used layer, not always the tree root. Misunderstanding that invariant can leak memory or miss sync state. Seqno comparison must account for wraparound.

## Test/build signals
Selftests include `selftests/i915_syncmap.c`. Runtime signals are reduced duplicate dependency emission and correct synchronization ordering across fence contexts.

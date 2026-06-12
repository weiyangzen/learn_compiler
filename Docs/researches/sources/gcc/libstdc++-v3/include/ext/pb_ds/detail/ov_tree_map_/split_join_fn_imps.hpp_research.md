# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/ov_tree_map_/split_join_fn_imps.hpp
## Purpose
Implements split and join operations for the ordered-vector tree by rebuilding contiguous storage around key boundaries.

## Important APIs/Data Structures
`split(key, other)` partitions the sorted array around `upper_bound(key)` and materializes two fresh array-backed containers.
`join(other)` verifies that the two ranges are strictly disjoint and then concatenates them in sorted order.
`value_swap` and `copy_from_ordered_range` from the construction file are the main helpers used to commit rebuilt representations.

## Control Flow
`split` first handles degenerate cases: empty source, split before the minimum key, split at/after the maximum key, and size-one containers. In the general case it locates the first element that should move to `other`, constructs temporary containers for both halves, rebuilds metadata, and swaps the new payloads into place. `join` similarly checks trivial empty cases, then proves that one container lies strictly before the other under `Cmp_Fn`. If the ranges overlap, it throws `join_error`; otherwise it copies the two already sorted ranges into a single new contiguous buffer and clears `other`.

## Dependencies
Depends on comparator semantics, `upper_bound`, linear iterators, copy helpers, metadata update routines, and exception support from PBDS.

## Integration Points
These operations implement the ordered associative split/join API exposed by the main class. They also provide a clear contrast with pointer-based tree families: rather than rewiring nodes, this container reconstructs arrays and then recomputes policy metadata.

## Risks
Both operations are O(n) and allocate fresh storage, so they are much heavier than split/join on pointer-based balanced trees. They also assume the two joined ranges are already globally ordered and non-overlapping; violating that precondition throws. All existing iterators become invalid after the rebuild.

## Test/Build Signals
Useful signals are stable split boundaries around present and absent keys, `join_error` on overlap, preserved sorted order after concatenation, and successful policy-metadata refresh on both resulting containers.

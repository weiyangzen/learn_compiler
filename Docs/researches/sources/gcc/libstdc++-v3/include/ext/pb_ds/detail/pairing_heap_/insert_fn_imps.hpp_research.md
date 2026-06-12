# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pairing_heap_/insert_fn_imps.hpp
## Purpose
Implements insertion and key modification for the pairing heap.

## Important APIs/Data Structures
`push` allocates a new node through the base and returns a `point_iterator` handle.
`push_imp` melds a detached node with the current root by making one node the child of the other according to `Cmp_Fn`.
`modify` removes a node from its current position, overwrites its stored value, and reinserts it with `push_imp`.

## Control Flow
Insertion is single-node meld. The new node is detached, then either becomes the root of an empty heap, becomes the new root if it outranks the existing root, or becomes a child otherwise. `modify` does not attempt a localized decrease/increase-key strategy; it fully unlinks the node and melds it back as if newly inserted.

## Dependencies
Depends on the base heap node allocator, `make_child_of`, removal logic from `erase_fn_imps.hpp`, and comparator semantics.

## Integration Points
`push` and `modify` are core mutators used directly by public priority queue APIs. Returned `point_iterator` handles are later consumed by `erase` and `modify`.

## Risks
`modify` invalidates any assumptions about a node’s previous neighborhood. Because the code rewires nodes manually, stale sibling or parent pointers would corrupt the heap quickly. Comparator inversion mistakes would also silently swap min-heap/max-heap behavior.

## Test/Build Signals
Useful signals are correct root changes after inserting a dominating key, stable handles from `push`, and expected reprioritization after `modify` in debug and release builds.

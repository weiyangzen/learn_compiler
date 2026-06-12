# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pairing_heap_/split_join_fn_imps.hpp
## Purpose
Implements heap partitioning and melding for the pairing heap.

## Important APIs/Data Structures
`split(Pred, other)` linearizes the heap, prunes nodes satisfying the predicate into `other`, and rebuilds both heaps via repeated `push_imp`.
`join(other)` melds the two roots directly and adds sizes.
The implementation relies on the root node and sibling-list view produced by the base heap utilities.

## Control Flow
`split` starts by clearing `other`, then transforms the current heap into a linked-list representation. Pruned nodes are detached one by one, size counters are adjusted, and each detached node is reinserted into `other`. Remaining nodes are similarly reinserted back into `*this`, producing two valid heaps. `join` is much cheaper: it handles trivial empty cases and otherwise makes the lower-priority root a child of the higher-priority root in one meld step.

## Dependencies
Depends on base helpers `to_linked_list`, `prune`, `make_child_of`, and on `push_imp` from the insert implementation.

## Integration Points
These functions implement the advanced heap APIs exposed by `pairing_heap_.hpp` and used by PBDS priority queue wrappers when the chosen tag supports split/join semantics.

## Risks
`split` is effectively a full structural rebuild and invalidates old handles conceptually even if node objects survive. Size accounting must stay synchronized between both heaps during the detach/reinsert loop. `join` assumes both heaps share compatible comparator semantics.

## Test/Build Signals
Good signals are stable partitioning by predicate, preserved heap order on both results, zeroed donor heap after `join`, and no debug failures on repeated split/join cycles.

# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/trie_policy/order_statistics_imp.hpp

## Purpose
Implements order-statistics queries and the node-update functor that maintains subtree rank metadata.

## Important APIs/Data Structures
Primary functions/methods:
- `find_by_order`
- `if`
- `while`
- `for`
- `order_of_key`
- `order_of_prefix`
- `return`
- `operator`

## Control Flow
- `find_by_order` walks child metadata in trie order and returns either a leaf value or the rightmost element under a subtree when the requested rank falls past a node's metadata total.
- `order_of_prefix` walks children from right to left, accumulating metadata for lexicographically smaller sibling subtrees until it finds the subtree compatible with the queried prefix.
- The node-update callback stores `1` for leaves and otherwise sums child metadata, making prefix counts available to both exact and prefix-order queries.

## Dependencies
- The node-update code depends on iterator facades supplied by the concrete tree/trie container and on metadata types selected by the corresponding `node_metadata_selector` header.

## Integration Points
Integrates with pat-trie style containers and user-provided access traits. The order-statistics and prefix-search helpers assume trie nodes expose children, valid-prefix ranges, and metadata through standard iterator adapters.

## Risks
- Incorrect metadata propagation silently corrupts rank queries without necessarily breaking ordinary lookup or iteration.

## Test/Build Signals
- There are no explicit runtime tests in the header; confidence comes from compiling the owning containers and exercising the exposed operations in container-level tests.

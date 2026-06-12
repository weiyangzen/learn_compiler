# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/tree_policy/order_statistics_imp.hpp

## Purpose
Implements order-statistics queries and the node-update functor that maintains subtree rank metadata.

## Important APIs/Data Structures
Primary functions/methods:
- `find_by_order`
- `while`
- `if`
- `order_of_key`
- `operator`
- `const_cast<metadata_reference>`
- `~tree_order_statistics_node_update`

## Control Flow
- `find_by_order` descends by comparing the requested rank with left-subtree metadata until it lands on the node with the matching in-order position.
- `order_of_key` accumulates skipped left-subtree sizes and current nodes while traversing with the tree comparator.
- The node-update functor stores `1 + left_rank + right_rank` into metadata so subsequent rank queries stay O(log n).

## Dependencies
- The node-update code depends on iterator facades supplied by the concrete tree/trie container and on metadata types selected by the corresponding `node_metadata_selector` header.

## Integration Points
Integrates with tree containers that opt into node updates, especially order-statistics wrappers. The metadata selector decides whether nodes store real metadata, and the update functor is invoked from tree rotations and splice operations.

## Risks
- Incorrect metadata propagation silently corrupts rank queries without necessarily breaking ordinary lookup or iteration.

## Test/Build Signals
- There are no explicit runtime tests in the header; confidence comes from compiling the owning containers and exercising the exposed operations in container-level tests.

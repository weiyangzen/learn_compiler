# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/tree_policy.hpp

## Purpose
This header defines PBDS tree node-update policies, specifically order-statistics support for tree-based containers. It describes the interface a tree must expose so policy code can compute ranks and answer order queries.

## Important APIs/data structures
- `tree_order_statistics_node_update<Node_CItr, Node_Itr, Cmp_Fn, _Alloc>`
- Public API: `find_by_order`, `order_of_key`, and the node-update call operator `operator()(node_iterator, node_const_iterator) const`.
- Metadata type is `size_type`, stored per node.
- Base class is `detail::branch_policy<Node_CItr, Node_Itr, _Alloc>`, which supplies key and value reference types.
- Pure virtual hooks: `node_begin`, `node_end`, and `get_cmp_fn`.

## Control flow
The header declares the interface and pulls in `detail/tree_policy/order_statistics_imp.hpp` for the actual algorithms. At update time, the tree calls the policy functor on a node, and the implementation recomputes subtree metadata. Query flow then uses root access plus metadata to descend left/right until the requested order or key rank is resolved.

## Dependencies
It depends on `<iterator>`, `detail/type_utils.hpp`, and `detail/branch_policy/branch_policy.hpp`. The implementation body lives in the included `order_statistics_imp.hpp`, so this header is both API contract and inclusion point for inline definitions.

## Integration points
Ordered PBDS trees can install this node-update policy to gain `find_by_order` and `order_of_key` semantics. The tree implementation must provide the virtual traversal hooks and maintain node metadata storage compatible with `metadata_type`.

## Risks
The contract is subtle: wrong metadata propagation or inconsistent `cmp_fn` semantics would corrupt rank calculations silently. The policy also assumes the host tree’s node iterators and end iterators obey branch-policy conventions. Any mismatch in node layout or update calling discipline breaks order statistics.

## Test/build signals
The presence of pure virtual hooks means this header does not stand alone; it compiles only when embedded in a conforming tree implementation. Strong test signals are rank-update regression tests after insert/erase/rotation, off-by-one checks for `find_by_order`, and comparisons between `order_of_key` and sorted reference containers.

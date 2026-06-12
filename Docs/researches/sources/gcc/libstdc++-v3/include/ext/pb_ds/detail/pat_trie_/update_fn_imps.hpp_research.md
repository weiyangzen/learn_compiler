# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/update_fn_imps.hpp
## Purpose
Implements node-update dispatch for the active Patricia trie representation.

## Important APIs/Data Structures
`apply_update(node_pointer, null_node_update_pointer)` compiles to a no-op when no node-update policy exists.
`apply_update(node_pointer, Node_Update_*)` invokes `Node_Update_::operator()` with a node iterator for the current node and a null end iterator sentinel.
This design uses Patricia-trie node iterators instead of direct child value pointers.

## Control Flow
The file is intentionally minimal: it only bridges from container nodes to the user-supplied policy interface. Higher-level algorithms call it after structural modifications or during recursive rebuild/copy logic.

## Dependencies
Depends on the iterator types defined through `traits.hpp`/`pat_trie_base.hpp` and on the node-update policy contract expected by PBDS trie policies.

## Integration Points
Called from insertion, deletion, copying, and splitting code whenever metadata must be refreshed. It is the active metadata-update mechanism, unlike the stale-looking rotation helper file.

## Risks
Low local risk, but a mismatch between the expected node-update functor signature and the iterators supplied here would break policy integration at compile time.

## Test/Build Signals
Signals are successful compilation with both null and non-null node-update policies and correct metadata refresh after trie mutations.

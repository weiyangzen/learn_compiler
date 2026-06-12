# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/trie_policy.hpp

## Purpose
This header defines trie-specific policies for PBDS. It provides key element-access traits for string-like keys and two node-update policies: prefix-range search and trie order statistics.

## Important APIs/data structures
- `trie_string_access_traits<String, Min_E_Val, Max_E_Val, Reverse, _Alloc>`
- Access-trait API: `begin`, `end`, and `e_pos`, plus compile-time constants `reverse`, `min_e_val`, `max_e_val`, and `max_size`.
- `trie_prefix_search_node_update<Node_CItr, Node_Itr, _ATraits, _Alloc>` with `prefix_range` overloads and update functor.
- `trie_order_statistics_node_update<Node_CItr, Node_Itr, _ATraits, _Alloc>` with `find_by_order`, `order_of_key`, `order_of_prefix`, and metadata updates.
- Both policy classes derive from `detail::trie_policy_base`.

## Control flow
`trie_string_access_traits` maps keys to element iterators and alphabet positions. Prefix-search policy traverses child links via `next_child` using the supplied access traits, then returns iterator ranges spanning matching keys. Order-statistics policy stores subtree counts as metadata and resolves rank-based queries by descending the trie while summing child sizes.

## Dependencies
Direct dependencies are `<string>`, `detail/type_utils.hpp`, and `detail/trie_policy/trie_policy_base.hpp`. Algorithm bodies are delegated to `trie_string_access_traits_imp.hpp`, `prefix_search_node_update_imp.hpp`, and `order_statistics_imp.hpp`.

## Integration points
Trie containers plug in a key access policy and optionally one of the node-update policies. The virtual hooks (`begin`, `end`, `node_begin`, `node_end`, `empty`, `get_access_traits`) are the integration seam between generic policy code and the actual trie node structure.

## Risks
Alphabet bounds are compile-time constants and must be coherent with the real key type. A bad `e_pos` mapping or wrong `min_e_val`/`max_e_val` range can misindex child arrays. Prefix and order-statistics results also depend on the host trie updating metadata correctly after structural changes.

## Test/build signals
This header is heavily policy-driven and should be validated with compile-time trait instantiation plus runtime tests over normal and reversed string traversal, prefix-range boundaries, and rank calculations. The `PB_DS_STATIC_ASSERT` on `max_size >= 2` is an early build signal that alphabet configuration is valid.

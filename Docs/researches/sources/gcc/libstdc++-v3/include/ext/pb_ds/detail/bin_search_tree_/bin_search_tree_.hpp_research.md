# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/bin_search_tree_.hpp

## Purpose
This header declares the PBDS binary-search-tree implementation class used beneath tree-based PBDS containers. It provides the common structure, type plumbing, and implementation inclusion points for map/set variants built around a header-node BST design.

## Important APIs/Data Structures
- `PB_DS_BIN_TREE_NAME`: macro-selected class name (`bin_search_tree_map` or `bin_search_tree_set`) depending on whether mapped data is enabled.
- Main template parameters: `Key`, `Mapped`, `Cmp_Fn`, `Node_And_It_Traits`, `_Alloc`.
- Base classes:
  - optional debug base
  - optional tree-trace base
  - `Cmp_Fn`
  - `types_traits<Key, Mapped, _Alloc, false>`
  - `Node_And_It_Traits::node_update`
- Key members:
  - `m_p_head`: header/root/sentinel node handle
  - `m_size`: element count
  - `s_node_allocator`: static node allocator
- Major declared operations:
  - iteration (`begin`, `end`, `rbegin`, `rend`, node iterators)
  - search (`find`, `lower_bound`, `upper_bound`)
  - mutation (`insert_leaf`, `erase`, `clear`, rotations, split/join helpers)
  - policy hooks (`apply_update`, `update_to_top`)
  - debug validation functions

## Control Flow
- This header mostly declares the class shape and then includes separate `*_fn_imps.hpp` files that provide the actual algorithm bodies.
- The implementation model is a classic header-node BST: the sentinel supports efficient iteration and min/max tracking.
- Search and insertion APIs are declared in terms of leaf insertion and comparison-based navigation.
- Maintenance operations such as `rotate_left`, `rotate_right`, `update_subtree_size`, `apply_update`, and `update_to_top` show that balancing or node-augmentation policies are layered on top of the core BST structure.
- Split/join preparation and finish hooks indicate that structural bulk operations are part of the implementation contract.

## Dependencies
- PBDS support headers: exceptions, tree policy, equality-by-less, types traits, conditional deleter, type utilities, and optional debug/tree-trace bases.
- `<utility>`, `<functional>`, and debug support.
- The companion implementation files:
  - `constructors_destructor_fn_imps.hpp`
  - `iterators_fn_imps.hpp`
  - `debug_fn_imps.hpp`
  - `insert_fn_imps.hpp`
  - `erase_fn_imps.hpp`
  - `find_fn_imps.hpp`
  - `info_fn_imps.hpp`
  - `split_join_fn_imps.hpp`
  - `rotate_fn_imps.hpp`
  - `policy_access_fn_imps.hpp`

## Integration Points
- Used as the underlying implementation for PBDS tree containers selected through `assoc_container.hpp`.
- Tightly coupled to `Node_And_It_Traits`, which supplies node types, iterators, and the optional `node_update` policy used for augmented-tree behavior.
- Debug builds integrate with `debug_map_base`; tracing builds integrate with `tree_trace_base`.

## Risks
- This header is a coordination point for many macro-selected behaviors; small signature changes can break multiple generated map/set variants.
- Core structural correctness depends on included implementation files not visible here, so the declaration layer can hide substantial complexity.
- Static allocator state and header-node invariants are central to correctness; misuse can break iteration, ordering, and augmentation.
- Debug and tracing modes alter the base-class graph, so regressions can be mode-specific.

## Test/Build Signals
- Useful build signals are successful instantiation for both map and set modes and across different `Node_Update` policies.
- Runtime validation should cover iterator order, `find`/bound queries, insert/erase, rotations through balancing policies, and split/join behavior.
- `_GLIBCXX_DEBUG` builds provide extra assertion/consistency coverage via the declared validation hooks.

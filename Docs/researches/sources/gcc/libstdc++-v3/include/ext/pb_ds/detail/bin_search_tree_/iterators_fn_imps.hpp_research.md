# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/iterators_fn_imps.hpp

## Purpose
- Binds public iterator entry points to the tree sentinel layout for forward, reverse, and node-level traversal.

## Important APIs/Data Structures
- `begin`, `end`, `rbegin`, `rend`, `node_begin`, `node_end`, and const counterparts.
- Important data are the head sentinel slots that cache root, minimum, and maximum nodes.

## Control Flow
- Value iterators are constructed directly from sentinel-held extrema or the sentinel itself to represent end conditions.
- Node iterators expose either the root node or a null-node end marker without walking the structure.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- These accessors are simple, but they are fragile if any mutation path forgets to refresh sentinel min/max or root links.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

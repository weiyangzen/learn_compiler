# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/erase_fn_imps.hpp

## Purpose
- Owns physical node destruction, min/max repair after removal, and full-tree clearing for one binary-search-tree variant.

## Important APIs/Data Structures
- `actual_erase_node`, `update_min_max_for_erased_node`, `clear`, and `clear_imp`.
- Key state is `m_size`, the head sentinel min/max pointers, and recursive node links.

## Control Flow
- `actual_erase_node` decrements size, updates debug bookkeeping, destroys the node object, and returns storage to the allocator.
- `clear` walks the tree recursively through `clear_imp`, then reinitializes the sentinel and debug tracker so the container becomes empty but reusable.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- `update_min_max_for_erased_node` depends on iterator increment and decrement around the soon-to-be-removed node, so stale links would corrupt sentinel extrema.
- Recursive clear can become deep on pathologically unbalanced trees.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

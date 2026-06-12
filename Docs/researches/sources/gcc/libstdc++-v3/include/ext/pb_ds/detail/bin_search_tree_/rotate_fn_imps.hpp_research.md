# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/rotate_fn_imps.hpp

## Purpose
- Implements local tree rotations and subtree-metadata refresh logic used by self-adjusting or augmented tree variants.

## Important APIs/Data Structures
- `rotate_left`, `rotate_right`, `rotate_parent`, `update_subtree_size`, `apply_update`, and `update_to_top`.
- Key structures are parent/child links, `m_subtree_size`, and the optional `node_update` policy callback.

## Control Flow
- Each rotation rewires parent and child pointers around a pivot, then validates local consistency and refreshes metadata on the moved nodes.
- Update helpers either maintain raw subtree sizes or additionally invoke `node_update::operator()` while walking from a changed node toward the head sentinel.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- Rotation code is extremely pointer-sensitive; a single missed parent assignment corrupts traversal, balancing, and iterator behavior.
- Augmented trees rely on `apply_update` running in the right order, so metadata bugs can survive structural checks while breaking higher-level policies.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/r_erase_fn_imps.hpp

## Purpose
- Provides an alternate erase-and-clear implementation for tree instantiations that use a slightly different unqualified debug-erase hook.

## Important APIs/Data Structures
- Same core APIs as the regular erase header: `actual_erase_node`, `update_min_max_for_erased_node`, `clear`, and `clear_imp`.
- The notable difference is the unqualified `erase_existing` call and use of `Node` in the recursive destroy path.

## Control Flow
- The control flow matches the standard erase helper: decrement size, repair sentinel minima or maxima, recursively destroy subtrees, and reinitialize the empty-tree sentinel state.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- The behavior is intentionally near-duplicate, so drift between this header and `erase_fn_imps.hpp` is a maintenance risk for tree variants that include different erase backends.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

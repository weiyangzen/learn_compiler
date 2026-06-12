# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/split_join_fn_imps.hpp

## Purpose
- Supplies precondition checks and finishing steps for tree split and join operations, plus a recursive node counter used by validation.

## Important APIs/Data Structures
- `join_prep`, `join_finish`, `split_prep`, `split_finish`, and `recursive_count`.
- Uses sentinel-cached minima and maxima to decide whether two trees can be joined or whether a split key trivially sends all nodes to one side.

## Control Flow
- `join_prep` compares the extreme keys of both trees, optionally swaps value state to normalize ordering, and folds sizes before the caller performs structural merging.
- `split_prep` clears the destination tree, handles empty and all-left or all-right cases, then `split_finish` recomputes sizes from subtree metadata and refreshes sentinel extrema.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- These helpers assume subtree-size metadata is already valid; if rotations or inserts skipped updates then `split_finish` computes the wrong sizes.
- Comparator misuse can turn valid joins into `join_error` exceptions or silently swap the wrong operand into place.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

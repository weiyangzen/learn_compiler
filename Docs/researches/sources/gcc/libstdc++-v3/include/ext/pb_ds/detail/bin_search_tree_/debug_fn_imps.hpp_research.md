# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/debug_fn_imps.hpp

## Purpose
- Provides deep debug-mode validation for tree shape, ordering, iterator behavior, and consistency with the auxiliary debug key tracker.

## Important APIs/Data Structures
- `assert_valid`, `structure_only_assert_valid`, `assert_node_consistent`, `assert_min`, `assert_max`, `assert_iterators`, `assert_consistent_with_debug_base`, and `assert_size`.
- Uses range pairs returned by recursive node checks to verify BST ordering boundaries.

## Control Flow
- Validation first checks sentinel and root structure, then recursively descends left and right subtrees to verify parent links and comparator ordering.
- A second pass cross-checks iteration order against `lower_bound` and `upper_bound`, then compares traversed keys against `debug_base` and stored `m_size`.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- These checks are expensive and recursive, so they are only suitable for debug builds and can become costly on large trees.
- Any mismatch between iterator semantics and structural invariants will surface here, which makes this file sensitive to changes in iterator or split/join logic.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

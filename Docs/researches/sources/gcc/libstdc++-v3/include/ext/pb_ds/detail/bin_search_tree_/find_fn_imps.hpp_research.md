# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/find_fn_imps.hpp

## Purpose
- Implements lookup primitives for exact search and bound-style navigation in the tree.

## Important APIs/Data Structures
- `lower_bound`, `upper_bound`, and `find` in const and non-const forms, all returning point iterators.
- The important structure is the walk over `node_pointer` candidates using `Cmp_Fn` against `PB_DS_V2F` key extraction.

## Control Flow
- Bound queries descend from the root, updating a best-so-far candidate when the comparator indicates the current node could satisfy the bound.
- `find` follows the search path until the first node not less than the key, then confirms equality by testing the reverse comparator relation before returning end.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- Comparator asymmetry or a non-strict weak ordering would break the equality test that is implemented through paired less-than checks.
- All search routines assume the sentinel root and subtree ordering invariants already hold.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

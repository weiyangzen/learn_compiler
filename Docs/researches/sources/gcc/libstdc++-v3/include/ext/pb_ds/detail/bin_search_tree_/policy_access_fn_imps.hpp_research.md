# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/policy_access_fn_imps.hpp

## Purpose
- Exposes the comparator policy object stored as a base subobject of the tree implementation.

## Important APIs/Data Structures
- `get_cmp_fn()` and `get_cmp_fn() const` returning `Cmp_Fn&` or `const Cmp_Fn&`.
- The comparator lives in the tree object itself through base-class inheritance.

## Control Flow
- Both accessors simply cast the tree object to its comparator base and return that reference.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- This pattern assumes empty-base or base-subobject layout remains stable across tree flavors; accidental member shadowing would be hard to diagnose.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

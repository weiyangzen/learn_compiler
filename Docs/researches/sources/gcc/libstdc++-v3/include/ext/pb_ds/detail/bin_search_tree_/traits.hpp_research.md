# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/traits.hpp

## Purpose
- Defines tree traits that bind value storage, iterator families, node types, and policy-facing aliases for pb_ds binary-search-tree variants.

## Important APIs/Data Structures
- `bin_search_tree_traits` specializations, `types_traits`, allocator rebinding aliases, and iterator typedefs for point, reverse, and node traversal.
- The file chooses different type layouts for map-like versus set-like trees by specializing around `Mapped` and `null_type`.

## Control Flow
- Template specializations select the correct value traits and iterator instantiations, then expose a uniform trait surface to the rest of the tree implementation.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- A trait mismatch here propagates everywhere: iterator types, node metadata, and policy adapters all depend on these aliases being internally consistent.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

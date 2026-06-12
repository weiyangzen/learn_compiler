# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/node_iterators.hpp

## Purpose
- Defines lightweight node iterators that expose structural navigation and metadata access instead of value-order traversal.

## Important APIs/Data Structures
- `bin_search_tree_const_node_it_` and `bin_search_tree_node_it_`, plus `get_l_child`, `get_r_child`, comparison operators, and metadata typedefs.
- Carries raw `node_pointer` values and rebinds allocator traits to expose node and metadata references.

## Control Flow
- The iterators do not perform tree search; they simply wrap a node pointer and return child iterators or references derived from that pointer.
- The mutable iterator inherits the const iterator and re-exposes child access with mutable node-pointer types.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- Because the abstraction is so thin, invalid node lifetimes or stale pointers immediately become user-visible through these iterators.
- Metadata access assumes the node type chosen by surrounding traits actually carries the expected metadata member.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

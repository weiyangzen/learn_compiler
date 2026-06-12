# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/info_fn_imps.hpp

## Purpose
- Exposes constant-time container information queries for emptiness, logical size, and allocator capacity.

## Important APIs/Data Structures
- `empty`, `size`, and `max_size`.
- Reads `m_size` and `s_node_allocator.max_size()` without touching tree structure.

## Control Flow
- Each function is a trivial inline accessor, so there is no traversal or mutation path.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- The correctness of these accessors entirely depends on mutation paths updating `m_size` and allocator state consistently.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

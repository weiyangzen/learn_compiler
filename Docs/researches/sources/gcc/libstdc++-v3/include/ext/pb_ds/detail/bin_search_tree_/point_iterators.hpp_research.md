# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/bin_search_tree_/point_iterators.hpp

## Purpose
- Defines ordered value iterators for in-order traversal and the reverse-iterator wrappers used by tree containers.

## Important APIs/Data Structures
- `bin_search_tree_const_it_`, `bin_search_tree_it_`, and reverse-iterator adapter typedefs built from the point iterator classes.
- Stores the current node pointer and uses parent/child links plus the head sentinel to implement bidirectional traversal.

## Control Flow
- Dereference returns the node value, while increment and decrement climb parent links or descend toward the next in-order child to locate the successor or predecessor.
- Reverse iterators are layered on top of the forward iterators, so reverse traversal inherits the same node-navigation rules and debug assertions.

## Dependencies
- Built around `Cmp_Fn`, allocator rebinding, and the macro-expanded tree class defined by the surrounding pb_ds tree headers.
- Touches tree-local services such as `debug_base`, `node_update`, `traits_base`, and sentinel-head bookkeeping through `m_p_head`.

## Integration Points
- Participates in ordered tree containers that include these headers through `bin_search_tree_/traits.hpp` and related tree policy adapters.
- Iterator, split/join, rotation, and debug helpers are coupled through shared node layout and the sentinel-head convention.

## Risks
- Iterator increment and decrement are easy places to break if sentinel handling changes, especially at `begin`, `end`, `rbegin`, and `rend` boundaries.
- The file assumes parent links are always maintained, so tree rotations and erase paths must keep those links exact.

## Test/Build Signals
- The main build signal is successful template instantiation inside pb_ds tree containers; most logic is header-only and validated through compilation plus debug builds.
- Many functions contain `_GLIBCXX_DEBUG_ASSERT`, `PB_DS_ASSERT_VALID`, or `PB_DS_DEBUG_VERIFY`, so debug-mode coverage is the strongest local correctness signal.

# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/left_child_next_sibling_heap_/const_iterator.hpp

## Purpose
- Implements forward traversal over the heap’s left-child/next-sibling representation.

## Important APIs/Data Structures
- Defines `left_child_next_sibling_heap_const_iterator_<Node, _Alloc>` as a forward iterator layered on top of the point iterator base.
- Key operation is pre/post `operator++`, backed by a private `inc()` helper.

## Control Flow
- `inc()` descends to the leftmost node of the next sibling subtree when possible; otherwise it climbs through `m_p_prev_or_parent` until it finds an ancestor whose left-child chain was just exhausted.

## Dependencies
- Depends on the point iterator base and on the node linkage invariants.
- Includes: ext/pb_ds/detail/left_child_next_sibling_heap_/point_const_iterator.hpp, debug/debug.h.

## Integration Points
- Supports `begin()`/`end()` for whole-heap iteration and debug size checks based on iterator distance.

## Risks
- Traversal correctness depends completely on the dual-use parent/previous link field being maintained consistently.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_LEFT_CHILD_NEXT_SIBLING_HEAP_CONST_ITERATOR_HPP, PB_DS_CLASS_C_DEC, PB_DS_BASIC_HEAP_CIT_BASE, _GLIBCXX_DEBUG_ASSERT.
- Source size is 159 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.

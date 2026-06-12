# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp

## Purpose
- Defines the core left-child/next-sibling heap backend used by PBDS priority-queue style containers.
- Represents a heap-ordered forest with optional per-node metadata and optional debug invariants about root linkage.

## Important APIs/Data Structures
- Main class template is `left_child_next_sibling_heap<Value_Type, Cmp_Fn, Node_Metadata, _Alloc[, Single_Link_Roots]>`.
- Important types are `node`, `node_pointer`, `point_const_iterator`, `const_iterator`, and the allocator rebound types.
- Public API includes constructors, `swap`, `empty`, `size`, `max_size`, `begin/end`, `clear`, `trace`, and `get_cmp_fn`.

## Control Flow
- The class inherits `Cmp_Fn` and stores only `m_p_root` and `m_size`; almost all behavior is factored into included implementation shards.
- Protected helpers such as `make_child_of`, `bubble_to_top`, `actual_erase_node`, `to_linked_list`, and `prune` capture the structural algorithms.

## Dependencies
- Depends on `cond_dealtor.hpp`, `type_utils.hpp`, the heap node and iterator headers, and optional trace/debug macros.
- Includes: iterator, ext/pb_ds/detail/cond_dealtor.hpp, ext/pb_ds/detail/type_utils.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/node.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/point_const_iterator.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/const_iterator.hpp, iostream, debug/debug.h, ext/pb_ds/detail/left_child_next_sibling_heap_/constructors_destructor_fn_imps.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/iterators_fn_imps.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/debug_fn_imps.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/trace_fn_imps.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/insert_fn_imps.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/erase_fn_imps.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/info_fn_imps.hpp, ext/pb_ds/detail/left_child_next_sibling_heap_/policy_access_fn_imps.hpp.

## Integration Points
- Acts as the integration header that pulls in constructor, iterator, debug, trace, insert, erase, info, and policy-access implementations.

## Risks
- Pointer-rich tree structures are easy to corrupt; every child/sibling/parent rewrite must preserve the hybrid representation and optional debug root-link policy.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Optional tracing is compiled only when the matching `PB_DS_*_TRACE_` macro is defined.
- Macro conditions visible in the file include: PB_DS_LEFT_CHILD_NEXT_SIBLING_HEAP_HPP, PB_DS_LC_NS_HEAP_TRACE_, _GLIBCXX_DEBUG, PB_DS_CLASS_T_DEC, PB_DS_CLASS_C_DEC, _GLIBCXX_NODISCARD.
- Source size is 289 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.

# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/left_child_next_sibling_heap_/node.hpp

## Purpose
- Defines the heap node layout for left-child/next-sibling heaps, with and without metadata payloads.

## Important APIs/Data Structures
- Provides `left_child_next_sibling_heap_node_` primary and `null_type`-specialized structures.
- Fields are `m_value`, optional `m_metadata`, `m_p_l_child`, `m_p_next_sibling`, and `m_p_prev_or_parent`.

## Control Flow
- This is pure data layout; higher-level heap algorithms interpret `m_p_prev_or_parent` either as previous sibling or parent depending on context.

## Dependencies
- Depends on allocator rebound traits from `types_traits.hpp`.
- Includes: ext/pb_ds/detail/types_traits.hpp.

## Integration Points
- Shared by all heap algorithms, iterators, tracing, and debug checks in this subsystem.

## Risks
- The overloaded meaning of `m_p_prev_or_parent` is compact but easy to misuse in maintenance work.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp`.
- Macro conditions visible in the file include: PB_DS_LEFT_CHILD_NEXT_SIBLING_HEAP_NODE_HPP.
- Source size is 92 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.

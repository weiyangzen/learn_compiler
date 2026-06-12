# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/left_child_next_sibling_heap_/insert_fn_imps.hpp

## Purpose
- Implements node allocation and the low-level structural helpers used during heap insertion and node promotion.

## Important APIs/Data Structures
- Defines `get_new_node_for_insert` overloads, `make_child_of`, `parent`, and `swap_with_parent`.

## Control Flow
- Allocation paths use the no-throw-copy trait to choose a safer construction sequence.
- `make_child_of` prepends a node as a left child.
- `parent` walks `m_p_prev_or_parent` until it reaches an actual parent.
- `swap_with_parent` rewires links while maintaining root status if needed.

## Dependencies
- Depends on allocator behavior, `cond_dealtor`, simple-type detection, and the node layout.
- Includes: none directly in this file.

## Integration Points
- These helpers are the insertion-side counterpart to the erase and bubble operations.

## Risks
- The distinction between previous sibling and parent pointers is especially subtle in `parent` and `swap_with_parent`.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, _GLIBCXX_DEBUG_ASSERT.
- Source size is 178 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.

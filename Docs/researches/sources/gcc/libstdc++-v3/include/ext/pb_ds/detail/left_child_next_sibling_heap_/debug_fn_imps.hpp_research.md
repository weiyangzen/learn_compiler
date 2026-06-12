# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/left_child_next_sibling_heap_/debug_fn_imps.hpp

## Purpose
- Implements structural validation for the left-child/next-sibling heap.

## Important APIs/Data Structures
- Defines `assert_valid`, `assert_node_consistent`, `assert_iterators`, `assert_size`, `size_under_node`, and `degree`.

## Control Flow
- Validation checks root-parent conventions, node linkage consistency, iterator traversal count, and recursive size totals.

## Dependencies
- Depends on `_GLIBCXX_DEBUG`, iterator support, and recursive access to node children/siblings.
- Includes: none directly in this file.

## Integration Points
- Called via `PB_DS_ASSERT_VALID` throughout heap operations in debug builds.

## Risks
- Recursive validation is expensive and can hit deep recursion on degenerate structures.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, _GLIBCXX_DEBUG, PB_DS_CLASS_T_DEC, PB_DS_DEBUG_VERIFY.
- Source size is 140 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.

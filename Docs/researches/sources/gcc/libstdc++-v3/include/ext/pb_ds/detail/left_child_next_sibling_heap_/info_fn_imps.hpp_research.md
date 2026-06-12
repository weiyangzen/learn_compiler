# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/left_child_next_sibling_heap_/info_fn_imps.hpp

## Purpose
- Supplies constant-time emptiness, size, and max-size queries for the heap backend.

## Important APIs/Data Structures
- Defines `empty()`, `size()`, and `max_size()`.

## Control Flow
- All accessors are simple reads of `m_size` or allocator capacity.

## Dependencies
- Depends on correct `m_size` updates across insert/erase operations.
- Includes: none directly in this file.

## Integration Points
- Backs the public container information API.

## Risks
- Any mismatch between `m_size` and actual node count is user-visible here and also triggers debug failures elsewhere.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, _GLIBCXX_NODISCARD.
- Source size is 68 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.

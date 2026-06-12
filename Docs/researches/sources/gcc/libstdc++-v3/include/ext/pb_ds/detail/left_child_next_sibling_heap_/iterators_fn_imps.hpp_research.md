# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/left_child_next_sibling_heap_/iterators_fn_imps.hpp

## Purpose
- Implements heap `begin()` and `end()` for const and non-const traversal.

## Important APIs/Data Structures
- Defines `begin()`/`begin() const` and `end()`/`end() const`.

## Control Flow
- `begin()` descends from the root to the leftmost reachable child so iteration starts at the first node in the heap’s traversal order.
- `end()` is always a null iterator.

## Dependencies
- Depends on iterator classes and root/child linkage invariants.
- Includes: none directly in this file.

## Integration Points
- Used directly by range-style iteration and indirectly by debug size checks.

## Risks
- Traversal order is representation-driven rather than heap-priority order; consumers must not confuse iteration with repeated top extraction.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC.
- Source size is 91 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.

# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/iterator_fn_imps.hpp

## Purpose
- Implements begin/end traversal for the probing hash table.

## Important APIs/Data Structures
- Defines non-const and const `begin()` plus `end()` returning the static sentinel iterators.

## Control Flow
- `begin()` scans the entry array until it finds the first `valid_entry_status`; `end()` returns a prebuilt null sentinel.

## Dependencies
- Depends on entry statuses and the unordered iterator classes injected from the iterator headers.
- Includes: none directly in this file.

## Integration Points
- Supports range-style iteration over the open-addressing table despite internal tombstones and empty slots.

## Risks
- Iteration order is physical table order, not insertion order; resizing changes traversal order and can surprise tests that over-assume stability.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC.
- Source size is 86 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.

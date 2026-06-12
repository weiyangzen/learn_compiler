# Research: sources/linux/scripts/include/hashtable.h

## Purpose
This header provides a compact kernel-style hash table API for host-side scripts, built on the lightweight hlist implementation in `list.h`.

## Important APIs/Data Structures
Macros include `HASHTABLE_DECLARE`, `HASHTABLE_DEFINE`, `HASH_SIZE`, `hash_head`, `hash_init`, `hash_add`, `hash_for_each`, `hash_for_each_safe`, `hash_for_each_possible`, and `hash_for_each_possible_safe`. `hash_del()` wraps `hlist_del_init()`.

## Control Flow
Tables are fixed-size arrays of `struct hlist_head`. Adds insert nodes at the head of the bucket selected by `key % HASH_SIZE(table)`. Iteration macros expand to bucket loops or bucket-local hlist traversal.

## Dependencies
It includes `array_size.h` and `list.h`. Callers must embed `struct hlist_node` members in their objects and supply key values.

## Integration Points
`genksyms.c` uses `HASHTABLE_DEFINE`, `hash_add`, `hash_del`, and `hash_for_each_possible` for its symbol database.

## Risks
`HASH_SIZE()` only works on actual arrays, not pointers. Bucket selection is modulo-based and depends on caller hash quality. Iteration macros introduce loop variables and require compatible compiler extensions from `list.h`.

## Test/Build Signals
Signals are successful host compilation and correct add/find/delete behavior in tools like `genksyms`, including occupancy debug output.

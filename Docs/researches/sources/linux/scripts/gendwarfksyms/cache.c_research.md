# Research: sources/linux/scripts/gendwarfksyms/cache.c

## Purpose
`cache.c` implements a small integer cache used by `gendwarfksyms` to record whether addresses or IDs have already been processed.

## Important APIs/Data Structures
`struct cache_item` stores `key`, `value`, and hash linkage. Public functions are `cache_set()`, `cache_get()`, `cache_init()`, and `cache_free()`. The hash table storage is declared inside `struct cache` in `gendwarfksyms.h`.

## Control Flow
`cache_set()` allocates an item and adds it to the hash bucket keyed by `hash_32(key)`. `cache_get()` scans matching bucket entries and returns the stored value or `-1`. `cache_free()` frees all items and reinitializes the table.

## Dependencies
It depends on hash/list helpers and allocation wrappers included through `gendwarfksyms.h`.

## Integration Points
`dwarf.c` uses caches for source-file privacy and per-symbol expansion tracking. `types.c` uses a cache to avoid recursively expanding the same type reference while calculating versions.

## Risks
`cache_set()` does not replace existing keys, so duplicate keys can accumulate and `cache_get()` returns the first matching inserted value. Callers use it as append-only marking, which fits current use but is not a general map.

## Test/Build Signals
Unit-style validation would check init, miss, set/get, duplicate behavior, and cleanup. Build validation comes from successful `gendwarfksyms` execution without leaks or stale expansion marks across symbols.

# Research: sources/linux/kernel/trace/tracing_map.c

## Purpose

`tracing_map.c` implements a preallocated, lock-free hash map used by tracing clients to aggregate values by compound keys. It supports sum fields, per-element variables, key fields, lookup/insert, clearing, and sorted snapshots for reporting.

## Important APIs/Data Structures

- Public map lifecycle: `tracing_map_create()`, `tracing_map_init()`, `tracing_map_destroy()`, and `tracing_map_clear()`.
- Field setup: `tracing_map_add_sum_field()`, `tracing_map_add_var()`, and `tracing_map_add_key_field()`.
- Data access: `tracing_map_insert()`, `tracing_map_lookup()`, `tracing_map_update_sum()`, `tracing_map_read_sum()`, variable setters/readers, and `tracing_map_sort_entries()`.
- Internal storage uses paged `struct tracing_map_array` instances for both hash entries and the element pool.
- Comparators include string, numeric signed/unsigned sizes, atomic64 sums, and no-op comparison.

## Control Flow

Clients create a map with a key size and optional element callbacks, add key and sum fields, then call `tracing_map_init()` to allocate all elements. Insertion hashes the full key with `jhash()`, linearly probes the doubled-size table, claims empty slots with `cmpxchg()`, pulls a preallocated element from `next_elt`, copies the full key, and publishes the element pointer after a write barrier. Lookups reuse the same probe path without claiming slots.

Sorting takes a snapshot by walking populated entries, creating `tracing_map_sort_entry` wrappers, warning on duplicate keys, sorting by a primary key or sum, and optionally sorting equal primary groups by a secondary key. Clear resets counters, the entry table, and element-local sums/variables without freeing the map.

## Dependencies

The file uses `jhash`, atomics, memory barriers, `sort()`, `vmalloc_array()`, page allocation, kmemleak annotations, and definitions from `tracing_map.h` and `trace.h`.

## Integration Points

Tracing histogram and aggregation code can attach private per-element data through `struct tracing_map_ops`. Sort entries are the reporting interface for users that should not traverse the sparse hash table directly. The exported comparator helpers let callers match trace field types to map ordering.

## Risks

The map never resizes and never reuses a claimed hash slot until clear, so capacity planning is important. Insertions can drop when the element pool is exhausted or when a competing insertion leaves a matching hash without a published value for too long. Callers must prevent concurrent writers during clear/destroy. In this snapshot, `tracing_map_elt_clear()` visibly contains a duplicated local declaration, which would be a compiler signal if present in the actual parsed file.

## Test/Build Signals

Useful checks include compiling with tracing histogram users, inserting until `max_elts` to verify hit/drop counters, sorting by sum and key fields, clearing and reinserting, exercising client callbacks, and running under architectures/configurations that stress the memory-barrier assumptions around `entry->key` and `entry->val` publication.

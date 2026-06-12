# Research: sources/linux/drivers/md/dm-vdo/int-map.c

## Purpose
`int-map.c` implements an opaque map from 64-bit integer keys to non-NULL pointer values using hopscotch hashing. It provides fast open-addressed lookup, insertion, update, and removal without owning the stored values.

## Important APIs and Data Structures
- Public functions: `vdo_int_map_create()`, `vdo_int_map_free()`, `vdo_int_map_size()`, `vdo_int_map_get()`, `vdo_int_map_put()`, and `vdo_int_map_remove()`.
- `struct bucket` stores biased hop offsets, key, and value in a packed layout for cache locality.
- `struct int_map` tracks entry count, hash-neighborhood capacity, total allocated bucket count, and bucket array.
- Constants define default capacity, 255-bucket neighborhoods, maximum free-bucket probes, null hop offset, and default load factor.
- Hashing uses a CityHash-style 64-bit mix specialized for a `u64` key, then scales a 32-bit hash fraction by capacity instead of using modulo.

## Control Flow
- Creation scales requested capacity by `DEFAULT_LOAD`, allocates extra buckets so last neighborhoods do not wrap, and zeroes all buckets through `vdo_allocate()`.
- Lookup selects the home bucket with `select_bucket()` and walks the sorted hop list using biased offsets in `search_hop_list()`.
- Put first checks for an existing key through `update_mapping()`. If absent, `find_or_make_vacancy()` locates an empty bucket or repeatedly calls `move_empty_bucket()` to pull an empty slot into the target neighborhood.
- If no vacancy can be made within probe limits, `resize_buckets()` allocates a 1.5x larger table and reinserts all entries.
- Remove finds a victim, clears its value/key, splices it out of the hop list, decrements size, and returns the removed pointer.

## Dependencies
- Uses `memory-alloc` for tracked allocations, `logger` for resize logs, `permassert` for invariants, and `errors`/`numeric` includes for status and type support.
- Kernel dependencies are minimal: type definitions and min/max helpers.

## Integration Points
- Used by VDO runtime components to track in-flight keyed operations, including bio merge maps, logical LBN operations, and physical PBN locks.
- Callers must provide any necessary external locking; this implementation deliberately omits the concurrency features of hopscotch hashing.
- Values are opaque pointers and are not freed by map teardown or removal.

## Risks
- `NULL` values are invalid, so callers that need to store sentinel absence must wrap values.
- Resize is expensive and synchronous; callers on latency-sensitive paths should pre-size maps appropriately.
- There is no internal locking, and concurrent mutation without caller serialization can corrupt hop lists.
- The bucket is `__packed`, which favors memory/cache density but may produce less aligned key/value loads on some architectures.

## Test/Build Signals
- Build signals include dependency on `vdo_allocate()` and standard kernel integer types.
- Functional tests should cover insert, get, update with and without replacement, remove head/middle/tail hop entries, high-load insertion forcing relocation, resize, zero initial capacity, and rejection of `NULL` values.

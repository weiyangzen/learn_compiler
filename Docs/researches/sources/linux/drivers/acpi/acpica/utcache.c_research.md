# Research: sources/linux/drivers/acpi/acpica/utcache.c

## Purpose
`utcache.c` implements ACPICA's local object-cache backend when `ACPI_USE_LOCAL_CACHE` is enabled. It provides a lightweight freelist cache around OSL allocation primitives.

## Important APIs/data structures
- `acpi_os_create_cache()` allocates and initializes a `struct acpi_memory_list`.
- `acpi_os_purge_cache()` frees all cached objects while holding `ACPI_MTX_CACHES`.
- `acpi_os_delete_cache()` purges then frees the cache descriptor itself.
- `acpi_os_release_object()` returns an object to the cache or frees it if the cache is already full.
- `acpi_os_acquire_object()` obtains a cached object or allocates a new one.
- The cache descriptor tracks `list_head`, `object_size`, `max_depth`, `current_depth`, and optional debug statistics.

## Control flow
Create is simple validation plus allocation/zero-init of the cache descriptor. Acquire and release form the core loop. Release checks `current_depth` against `max_depth`: if full, it frees the object; otherwise it locks the cache mutex, stamps the object with `0xCA`, marks its descriptor type as cached, links it at the freelist head, increments depth, and unlocks.

Acquire locks the cache mutex, updates request statistics, and either pops an existing object from `list_head` or allocates a new one. Cached objects are zeroed before return; newly allocated objects also update occupancy statistics in debug builds.

## Dependencies
- Entire file is compiled only under `ACPI_USE_LOCAL_CACHE`.
- Uses mutex helpers `acpi_ut_acquire_mutex()` and `acpi_ut_release_mutex()` with `ACPI_MTX_CACHES`.
- Relies on descriptor-pointer macros like `ACPI_GET_DESCRIPTOR_PTR`, `ACPI_SET_DESCRIPTOR_PTR`, and `ACPI_SET_DESCRIPTOR_TYPE`.
- Uses OSL allocation/free.

## Integration points
The caches created in `utalloc.c` are backed by this implementation when local caching is enabled. That means namespace nodes, operand objects, parser nodes, and state objects all depend on these freelists for allocation performance.

## Risks
- `acpi_os_release_object()` checks fullness before taking the cache mutex, so the depth comparison is optimistic and could race if the calling environment were not already serialized enough. The surrounding ACPICA usage likely tolerates this, but the code is not a fully strict concurrent cache.
- Cached objects are filled with `0xCA` and retyped as cached descriptors, which is useful for debugging but means stale users can observe intentionally poisoned memory.
- Purge/delete assume the freelist links are valid descriptor pointers; corruption here would cascade into free-time crashes.

## Test/build signals
No tests are present. Build behavior is binary: the entire file disappears without `ACPI_USE_LOCAL_CACHE`. Runtime signals include cache hit/miss statistics in debug builds and allocation/free counters under `ACPI_DBG_TRACK_ALLOCATIONS`.

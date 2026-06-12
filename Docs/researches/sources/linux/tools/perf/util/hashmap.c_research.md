# Research: sources/linux/tools/perf/util/hashmap.c

## Purpose
`hashmap.c` implements a generic, non-thread-safe chained hashmap used by perf utility code for pointer- or integer-sized keys and values.

## Important APIs and Data Structures
- `hashmap__init`, `hashmap__new`, `hashmap__clear`, and `hashmap__free` manage map lifecycle.
- `hashmap__size` and `hashmap__capacity` expose table state.
- `hashmap_insert` implements add, set, update, and append strategies.
- `hashmap_find` and `hashmap_delete` perform lookup and removal.
- Internal helpers include `hashmap_add_entry`, `hashmap_del_entry`, `hashmap_needs_to_grow`, `hashmap_grow`, and `hashmap_find_entry`.

## Control Flow
Maps start with no bucket array. Insert computes a hash, optionally finds an existing key depending on strategy, grows the table when empty or above roughly 75 percent load, then adds a new entry to the selected bucket. Growth allocates a larger bucket array and relinks existing entries based on the new capacity bits. Clear frees entries and buckets but leaves key/value ownership to callers unless they free those before clearing.

## Dependencies
The file depends on standard allocation/error headers, Linux `ERR_PTR`/`IS_ERR_OR_NULL`, and definitions/macros from `hashmap.h`. GCC poison directives prevent accidental use of kernel-only integer typedefs and `reallocarray`.

## Integration Points
Expression IDs, filename cache, per-package masks, and other perf utility structures use this generic map. The header macros wrap these raw long-based APIs with pointer casts and static assertions.

## Risks
The map is explicitly non-thread-safe. It does not own key/value payloads beyond the entry objects, so callers must manage replaced or cleared keys/values. `hashmap_find` computes `hash_bits` with current `cap_bits`; with an empty table this is safe because lookup then sees no buckets. Append strategy creates multimap chains where `find` returns the newest matching entry, which callers must understand.

## Test and Build Signals
Unit tests should cover all insertion strategies, replacement old-key/value returns, append/multimap iteration, deletion, growth, clear/free, and pointer/integer key usage. Build warnings around poisoned typedefs help keep the implementation userspace-safe.

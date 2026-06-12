# Research: sources/linux/tools/lib/bpf/hashmap.c

## Purpose

`hashmap.c` implements libbpf's generic, non-thread-safe chained hashmap. It stores `long`-sized keys and values, supports pointer use through macros in `hashmap.h`, grows buckets automatically, and provides add/set/update/append/delete/find operations.

## Important APIs/Data Structures

- Initialization and allocation: `hashmap__init()` and `hashmap__new()`.
- Cleanup: `hashmap__clear()` and `hashmap__free()`.
- Introspection: `hashmap__size()` and `hashmap__capacity()`.
- Mutation and lookup: `hashmap_insert()`, `hashmap_delete()`, and `hashmap_find()`.
- Internal helpers: `hashmap_add_entry()`, `hashmap_del_entry()`, `hashmap_needs_to_grow()`, `hashmap_grow()`, and `hashmap_find_entry()`.
- `struct hashmap` stores callbacks, callback context, bucket array, capacity, capacity bits, and entry count.
- `struct hashmap_entry` stores a key, value, and next pointer.

## Control Flow

New maps are initialized with caller-provided hash and equality functions and begin with no buckets. Inserts compute a bucket index from the current `cap_bits`; non-append strategies first search the bucket chain. `HASHMAP_SET` and `HASHMAP_UPDATE` replace an existing entry and optionally return old key/value, `HASHMAP_ADD` rejects existing keys, `HASHMAP_UPDATE` rejects missing keys, and `HASHMAP_APPEND` always creates another entry.

When the map is empty or would exceed roughly 75 percent load, `hashmap_grow()` allocates a larger bucket array, rehashes all existing entries into it, frees the old bucket array, and updates capacity metadata. Deletion finds the previous link pointer, unlinks the matching entry, returns old key/value if requested, frees the entry, and decrements size. Clearing walks all buckets with the safe iterator macro, frees every entry and the bucket array, and resets capacity and size to zero.

## Dependencies

The implementation depends on standard allocation/error headers, `linux/err.h` for `ERR_PTR` and `IS_ERR_OR_NULL`, and declarations/macros from `hashmap.h`. It deliberately poisons kernel-only integer typedefs and `reallocarray()` to keep libbpf userspace code portable and using libbpf-approved allocation patterns.

## Integration Points

The hashmap is used by other libbpf internals that need small generic maps, including `btf_dump.c` for duplicate type and identifier names. Callers provide domain-specific hash/equality callbacks, so string, pointer, and integer keying all share this implementation.

## Risks

The map is explicitly non-thread-safe. Keys and values are stored as `long`, so callers must obey the pointer/integer size contract enforced by header macros. The implementation never frees pointed-to key/value payloads during normal clear/free; ownership remains with callers unless a user-specific cleanup loop is done first. Rehashing prepends entries into new buckets and may change iteration order. There is no shrinking, so long-lived maps can retain high capacity after deletions.

## Test/Build Signals

Build signals include clean userspace compilation with poisoned typedefs and no accidental `reallocarray()` use. Behavioral tests should cover all insert strategies, replacement old-key/old-value returns, append/multimap lookup behavior, growth from empty maps, delete from head and middle of chains, clear/free on empty maps, pointer keys/values through macros, and collision-heavy hash functions.

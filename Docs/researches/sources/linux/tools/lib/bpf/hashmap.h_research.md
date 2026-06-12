# Research: sources/linux/tools/lib/bpf/hashmap.h

## Purpose

`hashmap.h` declares libbpf's generic non-thread-safe hashmap interface and type-safe convenience macros. It provides hashing utilities, callback types, storage structs, insert strategy definitions, lookup/delete wrappers, and iteration macros.

## Important APIs/Data Structures

- Hash utilities: `hash_bits()` and `str_hash()`.
- Callback types: `hashmap_hash_fn` and `hashmap_equal_fn`.
- Core structs: `struct hashmap_entry` and `struct hashmap`.
- Lifecycle declarations: `hashmap__init()`, `hashmap__new()`, `hashmap__clear()`, and `hashmap__free()`.
- Introspection declarations: `hashmap__size()` and `hashmap__capacity()`.
- Insert strategy enum: `HASHMAP_ADD`, `HASHMAP_SET`, `HASHMAP_UPDATE`, and `HASHMAP_APPEND`.
- Public wrappers: `hashmap__insert()`, `hashmap__add()`, `hashmap__set()`, `hashmap__update()`, `hashmap__append()`, `hashmap__delete()`, and `hashmap__find()`.
- Iteration macros: `hashmap__for_each_entry()`, `hashmap__for_each_entry_safe()`, `hashmap__for_each_key_entry()`, and `hashmap__for_each_key_entry_safe()`.

## Control Flow

The header presents `hashmap_insert()`, `hashmap_delete()`, and `hashmap_find()` as raw `long`-based functions, then wraps them in macros that cast caller keys and values to `long`. `hashmap_cast_ptr()` uses `_Static_assert` to ensure optional output pointers refer to a long-sized object or are constant `NULL`.

`hash_bits()` mixes a hash value with multiplicative hashing and returns the requested number of upper bits, matching the bucket count tracked by `cap_bits`. Iteration macros scan every bucket, scan safely while allowing deletion, or scan only the bucket that could contain entries for a specific key and filter entries with the map's equality callback.

## Dependencies

The header depends only on standard boolean, size, and integer-limit headers. It is implemented by `hashmap.c` and consumed by libbpf internals such as `btf_dump.c`. The static assertions require a compiler supporting `_Static_assert` and GNU statement-expression style macro bodies.

## Integration Points

Callers use the header to instantiate maps with custom hash/equality functions and to store either integer-sized values or pointers. The exposed iterator macros are part of the ownership model: callers that own pointed-to keys or values can walk entries before freeing or clearing the map.

## Risks

The interface stores everything as `long`, so it is inappropriate for values larger than a pointer-sized integer. The macros are convenient but expose internal buckets and entries to callers, so misuse can corrupt the map. Key-specific iteration depends on a stable hash/equality pair and a non-mutated bucket array during the loop unless the safe variant is used. `str_hash()` is simple and not collision-resistant, which is acceptable for internal utility use but not adversarial hash tables.

## Test/Build Signals

Build signals include successful inclusion from C files using pointer and integer keys without static assertion failures. Tests should exercise `hash_bits()` on 32- and 64-bit `size_t`, C-string hashing, macro casts for pointer outputs, all iteration macros on empty and populated maps, and safe deletion while iterating.

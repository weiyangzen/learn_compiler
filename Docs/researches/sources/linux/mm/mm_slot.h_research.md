# Research: sources/linux/mm/mm_slot.h

## Purpose

`mm_slot.h` defines a small shared helper abstraction for subsystems that maintain side metadata keyed by `struct mm_struct *`. It provides the common slot layout plus allocation, free, lookup, and insert helpers for hash-table based mm-to-slot mappings.

## Important APIs and Data Structures

- `struct mm_slot` contains an `hlist_node hash`, a `list_head mm_node`, and the associated `struct mm_struct *mm`.
- `mm_slot_entry(ptr, type, member)` wraps `container_of()` for embedding `struct mm_slot` in larger subsystem-specific records.
- `mm_slot_alloc(struct kmem_cache *cache)` allocates and zeroes an object from a slab cache with `GFP_KERNEL`, returning `NULL` when initialization left the cache unavailable.
- `mm_slot_free(struct kmem_cache *cache, void *objp)` frees a slot object to the slab cache.
- `mm_slot_lookup(_hashtable, _mm)` scans the hash bucket for the exact `mm` pointer.
- `mm_slot_insert(_hashtable, _mm, _mm_slot)` assigns the `mm` pointer and adds the slot to the hash table using the `mm` pointer value as the key.

## Control Flow

Callers allocate a subsystem-specific slot object from their kmem cache, typically embed `struct mm_slot`, initialize any extra fields, and call `mm_slot_insert()` to bind it to an `mm_struct`. Lookup computes the hash bucket from the `mm` pointer and linearly scans possible entries until it finds the matching `tmp_slot->mm`. Removal is not provided here; callers are expected to remove the `hash` and `mm_node` links according to their own locking and lifetime rules before calling `mm_slot_free()`.

## Dependencies

The header depends on `linux/hashtable.h` for `hash_for_each_possible()` and `hash_add()`, and on `linux/slab.h` for `kmem_cache_zalloc()` / `kmem_cache_free()`. It also relies on kernel list and hlist infrastructure through included headers.

## Integration Points

This helper is intended for MM-adjacent subsystems that keep per-`mm_struct` metadata in both a global/list ordering (`mm_node`) and a hash lookup path (`hash`). Because it is a header-only macro/inline helper, callers provide the concrete hash table, slab cache, outer object type, locking, mm lifetime pinning, and removal sequence.

## Risks

The macros do not perform locking, duplicate detection, reference management, or removal. Callers must serialize lookup/insert/delete against their hash table, ensure the `mm_struct` pointer remains valid while the slot is reachable, and avoid inserting duplicate slots for one `mm`. Pointer-value hashing is fast but assumes `mm` addresses are stable for the slot lifetime. `mm_slot_alloc()` returning `NULL` when the cache is unavailable means callers must handle initialization failure paths.

## Test and Build Signals

Build signals are mostly compile-time: callers must include this header with a properly declared kernel hash table and a compatible object embedding `struct mm_slot`. Runtime validation belongs to users of the helper: create, lookup-hit, lookup-miss, duplicate-prevention, removal, and cache-initialization-failure paths should be covered under the caller's locking model.

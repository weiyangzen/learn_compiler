# Research: sources/linux/fs/btrfs/lru_cache.h

## Purpose
This header defines the reusable Btrfs LRU cache data structures and public API. It documents the embedding and allocation contract for cache entries and exposes helpers for LRU inspection and safe reverse iteration.

## Important APIs/Data Structures
- `struct btrfs_lru_cache_entry` is the embeddable entry and must be the first field of the caller's allocation.
- Entry fields are `lru_list`, full 64-bit `key`, optional `gen`, and bucket `list`.
- `struct btrfs_lru_cache` stores the global LRU list, maple tree, current size, and maximum size.
- `btrfs_lru_cache_for_each_entry_safe()` iterates the LRU list from least recent toward most recent using the safe reverse list macro.
- `btrfs_lru_cache_lru_entry()` returns the oldest entry or `NULL`.
- Function declarations cover init, lookup, store, remove, and clear.

## Control Flow
Users initialize a cache with `btrfs_lru_cache_init()`, allocate objects whose first field is `struct btrfs_lru_cache_entry`, fill `key` and `gen`, then call `btrfs_lru_cache_store()`. Lookups return the embedded entry and update LRU order. Removal and clearing free entries through the implementation.

## Dependencies
The header depends on Linux type definitions, maple trees, and lists. It intentionally does not include locking primitives because synchronization is delegated to each cache user.

## Integration Points
- The header is paired with `lru_cache.c`, which enforces the documented allocation and offset-zero assumptions.
- Callers can use the iteration macro to trim or inspect cached objects while safely deleting entries.
- The full-key-in-entry design integrates with maple tree key limitations on 32-bit systems.

## Risks
- Violating the offset-zero rule causes `kfree()` in the implementation to free the wrong address.
- `gen` is only suitable when a small number of generations share a key because the implementation scans a linked list.
- The API does not express ownership transfer strongly; callers must know that remove/clear/free-on-evict releases the full object.
- Callers must provide their own locking for shared caches.

## Test/Build Signals
- Build success verifies that users include the correct kernel maple tree/list dependencies.
- Tests should cover embedded-object allocation, LRU helper behavior on empty and non-empty caches, duplicate generations, and cache clear freeing all entries.
- 32-bit build/runtime testing should validate multiple full `u64` keys sharing the same maple-tree index.

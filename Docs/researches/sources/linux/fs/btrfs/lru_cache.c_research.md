# Research: sources/linux/fs/btrfs/lru_cache.c

## Purpose
This file implements a small reusable Btrfs LRU cache backed by a maple tree for key lookup and a list for eviction order. It supports optional generations per key and is designed for cache entries embedded at offset zero in caller-owned kmalloc allocations.

## Important APIs/Data Structures
- Public APIs are `btrfs_lru_cache_init`, `btrfs_lru_cache_lookup`, `btrfs_lru_cache_store`, `btrfs_lru_cache_remove`, and `btrfs_lru_cache_clear`.
- `struct btrfs_lru_cache` contains `lru_list`, maple tree `entries`, current `size`, and `max_size`.
- `struct btrfs_lru_cache_entry` contains the LRU list node, 64-bit `key`, optional `gen`, and per-maple-tree-bucket linked-list node.
- The internal `match_entry()` scans the list stored at a maple-tree slot for an exact `key` and `gen` match.

## Control Flow
Initialization sets up the LRU list, initializes the maple tree, clears size, and stores the maximum size. Lookup loads the list head for the key from the maple tree, scans for an exact key/generation pair, and moves a hit to the tail of the LRU list.

Store allocates a list head for a new maple-tree slot. If the key is absent, it inserts the head and links the new entry. If the maple slot exists, it frees the new head, loads the existing head, rejects duplicate key/generation pairs with `-EEXIST`, and links the new entry to that bucket. If the cache is at `max_size`, the first LRU entry is removed before the new entry is added to the LRU tail.

Removal deletes the entry from both its per-key list and the global LRU list. If the per-key list becomes empty, the maple-tree slot is erased and the bucket head is freed. The entry itself is then freed and the cache size is decremented. Clear iterates over the LRU list and removes every entry.

## Dependencies
The implementation depends on Linux maple tree APIs, list APIs, kmalloc/kfree, GFP allocation flags, and Btrfs `ASSERT` from `messages.h`. It does not provide its own locking; callers must serialize access if the cache is shared.

## Integration Points
- Callers embed `struct btrfs_lru_cache_entry` as the first field of larger cache objects and pass that entry pointer to store/remove.
- The maple tree provides fast lookup by truncated platform key while the bucket list preserves full 64-bit key and generation matching.
- `btrfs_lru_cache_lru_entry()` and iteration macros in the header allow users to inspect or trim entries around this implementation.

## Risks
- Entries are freed with `kfree(entry)`, so embedding at offset zero and kmalloc allocation are required invariants.
- The code assumes a small number of generations per key because collisions are resolved by linear list scan.
- A duplicate `key`/`gen` store returns `-EEXIST` after freeing the temporary head but leaves ownership of `new_entry` with the caller.
- No internal locking means concurrent lookup/store/remove can corrupt lists or the maple tree unless externally protected.
- Eviction during store calls `btrfs_lru_cache_remove()`, which may free an object still referenced by the caller if ownership rules are unclear.

## Test/Build Signals
- Unit-style tests should cover init, hit/miss lookup, duplicate rejection, generation separation, LRU promotion on lookup, max-size eviction, explicit removal, and clear.
- 32-bit builds are important because maple-tree keys are `unsigned long`; full 64-bit keys with identical low bits must coexist in one bucket.
- Assertions catch removal from empty caches and mismatched maple-tree erase results in debug/assert builds.

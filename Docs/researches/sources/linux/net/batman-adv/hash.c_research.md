# Research: sources/linux/net/batman-adv/hash.c

## Purpose
Allocates, initializes, destroys, and assigns lockdep classes for batman-adv's simple hlist-based hash table abstraction.

## Important APIs/data structures
Exports `batadv_hash_new()`, `batadv_hash_destroy()`, and `batadv_hash_set_lock_class()`. The private `batadv_hash_init()` initializes every bucket head and per-bucket spinlock and resets the generation counter in `struct batadv_hashtable`.

## Control flow
Allocation creates the wrapper, bucket array, and lock array using atomic GFP allocations. On any allocation failure it frees earlier allocations and returns NULL. Destroy frees lock array, bucket array, and wrapper but deliberately does not free stored elements. Lock-class assignment iterates all bucket locks for lockdep.

## Dependencies
Uses Linux slab allocation, spinlock initialization, atomic counters, hlist heads, and lockdep APIs. The hash structure and inline add/remove operations are defined in `hash.h`.

## Integration points
Used by originator tables, BLA claim/backbone tables, DAT cache, and other batman-adv hash users. Callers are responsible for purging entries before `batadv_hash_destroy()`.

## Risks
`batadv_hash_destroy()` only destroys container storage; forgetting to remove entries leaks objects or leaves RCU callbacks unresolved. Allocation uses `GFP_ATOMIC`, so large hash creation can fail under pressure. Lockdep classes matter for nested hash operations such as BLA claim/backbone interaction.

## Test/build signals
Build verifies allocator helper macros and lockdep availability. Tests should cover allocation failure cleanup, empty table initialization, generation zeroing, destroy after explicit entry purge, and custom lock class assignment.

# Research: sources/linux/include/linux/rculist_bl.h

## Purpose
This header provides RCU-safe helpers for bit-lock hash lists (`hlist_bl`), combining lock-bit-aware list heads with lockless RCU traversal.

## Important APIs/data structures
Macros expose RCU first/next pointers: `hlist_bl_first_rcu()` and `hlist_bl_next_rcu()`. `hlist_bl_set_first_rcu()` publishes the first node while preserving the lock bit. `hlist_bl_first_rcu_dereference()` reads the first node under lockdep conditions tied to `hlist_bl_is_locked()`. Mutation helpers are `hlist_bl_del_rcu()` and `hlist_bl_add_head_rcu()`. Traversal macros are `hlist_bl_for_each_entry_rcu()` and `hlist_bl_for_each_entry_continue_rcu()`.

## Control flow
Writers hold the hlist bit lock, update node links, and publish the head with RCU assignment while retaining the lock mask. Readers traverse under RCU, masking out the lock bit from the head pointer and using raw RCU dereference for next links.

## Dependencies
It includes `linux/list_bl.h` and `linux/rcupdate.h`, depending on lock-bit list encoding and RCU pointer primitives.

## Integration points
Bit-lock hash tables that want small per-bucket locking and RCU readers use this header for bucket mutation and traversal.

## Risks
The head pointer low bit is a lock mask; publishing an unmasked or misaligned node pointer violates list invariants. Deleted nodes are not reinitialized and must not be freed before readers finish.

## Test/build signals
Signals include hlist_bl hash table builds, lockdep-clean mutations under bit locks, RCU traversal during add/delete, continuation traversal, and pointer lock-mask assertions.

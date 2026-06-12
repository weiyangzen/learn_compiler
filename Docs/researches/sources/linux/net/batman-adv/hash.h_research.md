# Research: sources/linux/net/batman-adv/hash.h

## Purpose
Defines the batman-adv hash table type, callback signatures, lifecycle prototypes, and inline add/remove operations.

## Important APIs/data structures
`struct batadv_hashtable` contains bucket heads, per-bucket spinlocks, size, and generation counter. Callback types are `batadv_hashdata_compare_cb`, `batadv_hashdata_choose_cb`, and `batadv_hashdata_free_cb`. Inline `batadv_hash_add()` inserts an RCU hlist node if no duplicate exists; `batadv_hash_remove()` finds and unlinks a matching node.

## Control flow
Add chooses a bucket, locks it, scans for duplicates through the compare callback, inserts with `hlist_add_head_rcu()`, increments generation, and returns 0, 1, or -1. Remove chooses the bucket, locks it, scans for a matching node, deletes with `hlist_del_rcu()`, increments generation, and returns the removed hlist node pointer as `void *`.

## Dependencies
Uses Linux hlist/RCU list primitives, spinlocks, atomics, lockdep definitions, and batman-adv core includes.

## Integration points
Shared by BLA, DAT, originator, and other hash-backed subsystems. Netlink dump code uses the generation counter to detect table changes during iteration.

## Risks
The remove function returns the hlist node pointer, so callers must convert it with the correct container type. Compare and choose callbacks must use the same key fields or duplicates and removals will be inconsistent. Insert/remove are write-locked per bucket but readers require appropriate RCU discipline.

## Test/build signals
Tests should cover duplicate add, successful add/remove, missing remove, generation increments, bucket collision handling, and caller conversion from removed node to container.

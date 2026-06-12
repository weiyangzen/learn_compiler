# Research: sources/linux/include/linux/hashtable.h

## Purpose
This header implements statically sized kernel hash-table helpers on top of `hlist_head` buckets.

## Important APIs/Data Structures
Macros define and declare tables (`DEFINE_HASHTABLE`, `DEFINE_READ_MOSTLY_HASHTABLE`, `DECLARE_HASHTABLE`), compute size and bits, initialize tables, add/delete nodes, test emptiness, and iterate buckets. RCU variants support lockless readers, and safe variants support deletion during iteration.

## Control Flow
Callers declare a bucket array, initialize it if needed, add objects using a key hashed by `hash_min()`, find candidates with `hash_for_each_possible*()`, iterate all buckets with `hash_for_each*()`, and delete nodes with normal or RCU deletion helpers.

## Dependencies
The header depends on hlist/list APIs, kernel macros, Linux hash helpers, and RCU hlist iteration support.

## Integration Points
Many kernel subsystems use these macros for small fixed-size hash maps where dynamic resizing is unnecessary. Embedded objects supply an `hlist_node` member used by the macros.

## Risks
The table size is compile-time derived; `HASH_BITS()` does not work on decayed pointers. Concurrency is caller-managed except for the RCU list primitives themselves. Hash bucket iteration returns candidate matches; callers must still compare keys.

## Test/Build Signals
Build signals include macro expansion across normal, read-mostly, RCU, and safe deletion users. Runtime signals include correct bucket placement, empty-table detection, key comparison by callers, and RCU grace-period correctness after deletion.

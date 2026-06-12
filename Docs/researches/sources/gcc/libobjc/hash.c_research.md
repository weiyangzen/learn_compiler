# Research: sources/gcc/libobjc/hash.c

## Purpose
`hash.c` implements a small chained-hash table used internally by the GNU Objective-C runtime. It is a general utility for pointer- or string-keyed maps rather than a dispatch-table implementation.

## Important APIs/Data Structures
Core types come from `objc-private/hash.h`: `struct cache`, `struct cache_node`, `cache_ptr`, `node_ptr`, `hash_func_type`, and `compare_func_type`. The exported operations are `objc_hash_new`, `objc_hash_delete`, `objc_hash_add`, `objc_hash_remove`, `objc_hash_next`, `objc_hash_value_for_key`, and `objc_hash_is_key_in_hash`.

## Control Flow
Creation allocates the cache object and its bucket array, requiring a power-of-two size so the precomputed mask can be used for indexing. Insertions allocate a new node, prepend it to the bucket list, update `used`, and trigger expansion at 75% fullness by allocating a larger table and reinserting all entries through the public iterator. Lookups and membership tests walk a single bucket chain, while deletion removes nodes by key and decrements the usage count.

## Dependencies
The file depends on runtime allocation functions from `objc/runtime.h`, assertions from `<assert.h>`, and hashing/comparison callbacks supplied by callers. Structural definitions and inline helper hash/comparison functions live in `objc-private/hash.h`.

## Integration Points
`init.c` uses these tables for duplicate-class tracking and the `+load` method cache, and the protocols subsystem declared in `objc-private/protocols.h` is designed to use the same primitive. Any runtime subsystem needing a lightweight map can reuse this implementation by supplying appropriate hash and compare functions.

## Risks
The API assumes correct caller behavior and uses assertions for many invariants, so duplicate inserts or removing absent keys can crash the process in debug or assertion-enabled builds. The table is also unsynchronized; thread safety must be supplied externally by callers such as `init.c` using `__objc_runtime_mutex`.

## Test/Build Signals
Build success is straightforward because the implementation has minimal dependencies. Runtime health is indicated by stable insert/lookup/remove behavior across expansions and by internal users such as duplicate-class filtering continuing to behave deterministically as table sizes grow.

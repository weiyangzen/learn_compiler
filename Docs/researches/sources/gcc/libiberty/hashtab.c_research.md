# Research: sources/gcc/libiberty/hashtab.c

## Purpose
Implements libiberty's expandable open-addressed hash table with deletion markers, customizable allocators, and helper hash/equality functions.

## Important APIs/Data Structures
Key APIs include the `htab_create*` family, `htab_delete`, `htab_empty`, `htab_find*`, `htab_find_slot*`, `htab_remove_elt*`, `htab_clear_slot`, `htab_traverse*`, `htab_collisions`, `htab_hash_string`, `htab_eq_string`, and `iterative_hash`. The main data structure is `struct htab`, which stores the entry array, size metadata, occupancy counters, collision stats, and function pointers for hash/equality/deletion/allocation.

## Control Flow
Lookups use double hashing with a prime-sized table and special empty/deleted sentinels. Insertions may trigger `htab_expand`, which allocates a new table and reinserts live entries; removals mark deleted slots without immediate compaction, and traversals optionally shrink overly sparse tables before iterating.

## Dependencies
Depends on `hashtab.h`, `libiberty.h`, standard memory/string headers, and integer-width support. Several helper paths assume a 32-bit-style `hashval_t` fast path but retain generic modulo fallbacks.

## Integration Points
This is a core utility container used throughout GNU toolchain code for pointer sets, string maps, filename maps, and other lightweight associative structures.

## Risks
The implementation is performance-sensitive and sentinel-based, so slot-state bugs are costly. Correct behavior depends on callers providing stable hash/equality functions and respecting ownership rules for elements and custom allocators.

## Test/Build Signals
No local unit tests are embedded. Runtime signals include collision statistics and resize behavior; meaningful validation needs insertion/removal/traversal tests plus stress on deleted-slot churn.

# Research: sources/linux/lib/lru_cache.c

## Purpose
This file implements the Linux `lru_cache` helper: a fixed-size cache of hot numbered objects with LRU tracking, hash lookup, in-use accounting, and change/commit state for users such as block replication code.

## Important APIs/Data Structures
- `lc_create()`, `lc_destroy()`, and `lc_reset()` manage cache lifetime and initial state.
- `lc_try_lock()` sets the cache locked flag for serialized updates.
- `lc_find()`, `lc_get()`, `lc_try_get()`, `lc_get_cumulative()`, `lc_put()`, and `lc_del()` manage element lookup, acquisition, release, and deletion.
- `lc_committed()` finalizes pending number changes.
- `lc_element_by_index()`, `lc_seq_printf_stats()`, and `lc_seq_dump_details()` expose inspection and seq_file output.
- `struct lc_element` and `struct lru_cache` fields are defined in `<linux/lru_cache.h>` and manipulated here via lists/hlist and counters.

## Control Flow
- Creation allocates the cache, element pointer array, hash table, and elements, then inserts all elements into the free/LRU state.
- Lookup hashes by element number and can optionally move a hit to the LRU front.
- Get paths try to find an existing element, otherwise prepare an unused/LRU element for number change and mark it pending/in-use depending on flags.
- Commit applies pending changes and clears flags; put decrements refcount and moves elements to LRU when no longer used.
- Reset and destroy tear down lists, counters, and backing allocations.

## Dependencies
- Includes module, bitops, slab, string, seq_file, and `<linux/lru_cache.h>`.
- Depends on caller-side serialization through `lc_try_lock()`/lock flags and on slab caches when callers provide one.

## Integration Points
- Exported general-purpose helper for kernel subsystems that need bounded hot-object tracking by numeric identifiers.
- Seq output integrates with debugfs/proc-style status reporting in users.

## Risks
- The cache has many internal flags (`LC_LOCKED`, pending changes, dirty/starving state); incorrect caller sequencing can corrupt state.
- Reference counts and in-use counters must balance exactly through get/put paths.
- Hash/list invariants are protected by caller discipline rather than internal heavy locking.
- Paranoia macros can reveal invariant breaks but are not a substitute for correct synchronization.

## Test/Build Signals
- Build signal: all exported `lc_*` symbols link for cache users.
- Runtime signal: users can create, get, reuse, commit, put, reset, and dump cache entries without invariant warnings or leaked elements.

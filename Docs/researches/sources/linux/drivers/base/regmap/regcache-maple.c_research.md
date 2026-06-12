# Research: sources/linux/drivers/base/regmap/regcache-maple.c

## Purpose
This file implements a Maple Tree based regcache backend. It is designed for sparse cached register ranges while still supporting coalesced contiguous blocks and efficient range deletion.

## Important APIs/data structures
The cache stored in `map->cache` is a `struct maple_tree`. Each tree entry is an allocated array of `unsigned long` values representing a contiguous register block covering `mas.index` through `mas.last`.

Key backend functions are `regcache_maple_read()`, `regcache_maple_write()`, `regcache_maple_drop()`, `regcache_maple_sync()`, `regcache_maple_init()`, `regcache_maple_exit()`, and `regcache_maple_populate()`.

## Control flow
Reads do an RCU maple lookup for the exact register and index into the returned contiguous block. Writes first try to find an existing block. If none exists, the code probes adjacent ranges, allocates a merged replacement block when possible, copies neighboring data, stores the new value, and replaces the relevant tree range under the maple lock.

Population groups contiguous `map->reg_defaults` entries into blocks and inserts them with `regcache_maple_insert_block()`. Drop walks the affected range, preserving partial lower or upper fragments outside the dropped span and erasing the original entries. Sync scans cached blocks over a target range, finds runs that still need hardware synchronization, and flushes each run either with raw writes or single writes through `regcache_maple_sync_block()`.

## Dependencies
This backend depends on Maple Tree APIs, RCU, and generic regcache helpers for value formatting and sync policy decisions.

## Integration points
`regcache.c` chooses this backend for `REGCACHE_MAPLE`. The backend relies on generic helper logic like `regcache_reg_needs_sync()`, `_regmap_raw_write()`, and `_regmap_write()` to decide and perform hardware synchronization.

## Risks
This backend has more moving parts than flat cache. It must coordinate RCU read-side walks with explicit maple locking for updates, and it allocates replacement blocks during merges and drops. The implementation assumes the regmap lock serializes higher-level users, which is why the maple lock is described as redundant but still required for lockdep assertions.

## Test/build signals
Good validation targets are sparse writes creating single-node ranges, adjacent writes merging ranges, region drops preserving edge fragments, and sync coalescing contiguous dirty values into raw writes when the transport supports them.

# Research: sources/linux/drivers/md/dm-vdo/indexer/sparse-cache.h

## Purpose

This header declares the sparse-cache interface and documents its central synchronization model: lockless read access by zone threads with carefully coordinated membership changes through barrier messages.

## Important APIs/Data Structures

It exposes opaque `struct sparse_cache` and forward-declares `struct index_zone`. APIs create/free the cache, test membership for a zone, update cache membership for a zone, invalidate all cached chapters, and search cached sparse chapter indexes for a record name.

## Control Flow

Index initialization creates the cache from geometry, capacity, and zone count. Zone workers call membership/search during request processing. When triage determines a missing sparse chapter should be loaded, every zone calls `uds_update_sparse_cache` with the same virtual chapter. Shutdown or volume invalidation calls free/invalidate.

## Dependencies

It includes `geometry.h` and `indexer.h` for geometry, record names, and public constants. Implementation dependencies are hidden in `sparse-cache.c`.

## Integration Points

`index.c` uses all of these functions for sparse-cache barriers and sparse lookup. Volume owns the cache pointer and supplies geometry/page map context used by implementation.

## Risks

The API does not encode the "all zones must call update" invariant in types, so callers must enforce it. `uds_sparse_cache_contains` takes a zone number and relies on it being in range. Search returns a record page number through an out parameter and uses `NO_CHAPTER` conventions shared with volume-index code.

## Test/Build Signals

Build signals include correct forward declarations and function signatures for `index.c`. Runtime validation should focus on update rendezvous and membership consistency across zones.

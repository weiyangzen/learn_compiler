# Research: sources/linux/include/trace/events/bcache.h

## Purpose
This header defines the `bcache` trace system for block cache request routing, cache hits, journaling, btree activity, garbage collection, allocator state, and writeback.

## Important APIs/Data Structures
Reusable event classes include `bcache_request`, `bcache_bio`, `bkey`, `btree_node`, `cache_set`, and `btree_split`. Events snapshot `struct bio`, `struct bcache_device`, `struct bkey`, `struct cache_set`, `struct btree`, and `struct cache` fields. Helpers such as `blk_fill_rwbs()`, `KEY_INODE()`, `KEY_OFFSET()`, `KEY_SIZE()`, and `KEY_DIRTY()` format IO and key state.

## Control Flow
Request and bio events record devices, sectors, lengths, and read/write flags. Cache read/write events add hit, writeback, and bypass decisions. Journal, btree, and GC events record cache-set UUIDs, key ranges, bucket ids, node counts, insertion status, and split/compact operations. Allocator events trace invalidation, allocation, and allocation failure counters.

## Dependencies
It includes `linux/tracepoint.h` and relies on bcache and block-layer structures available at call sites.

## Integration Points
Bcache request, journal, btree, GC, allocator, and writeback code can expose detailed state under `bcache:*`. The events integrate with block tracing conventions by using RWBS strings and device major/minor values.

## Risks
Several events dereference nested pointers such as disks, cache devices, btree keys, and bucket arrays. Tracepoints must be placed where those objects are valid. Event field widths should stay aligned with bcache key macros and sector sizes.

## Test/Build Signals
Signals include generated bcache event formats, readable UUID and key output, correct RWBS formatting, and runtime traces during cache hit/miss, journal pressure, btree split, GC, allocation failure, and writeback paths.

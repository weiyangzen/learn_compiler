# Research: sources/linux/include/linux/lru_cache.h

## Purpose
Declares DRBD's activity-log-oriented LRU cache framework for tracking index-to-label associations, active objects, pending changes, and persistent transaction boundaries.

## Important APIs/Data Structures
`struct lc_element` is embedded in tracked objects and holds hash collision linkage, LRU/free/in-use list linkage, refcount, index, current label, and pending new label. `struct lru_cache` holds LRU/free/in-use/to-be-changed lists, kmem cache metadata, element arrays, pending-change accounting, statistics, flags, and name. Flags include `LC_PARANOIA`, `LC_DIRTY`, `LC_LOCKED`, and `LC_STARVING`. APIs include `lc_create`, `lc_reset`, `lc_destroy`, `lc_get*`, `lc_find`, `lc_put`, `lc_committed`, transaction locks, stats dump helpers, and `lc_element_by_index`.

## Control Flow
Callers create a fixed-size tracked set, acquire elements by label, release them with `lc_put`, and commit pending label changes after persisting transactions. Transaction locking prevents `lc_get` from changing the set while metadata is written.

## Dependencies
Includes list, slab, bitops, string, and seq_file headers. Uses kernel hash lists, bit flags, and kmem caches.

## Integration Points
Designed for DRBD-style write intent logs and activity logs. It integrates with seq_file diagnostics and persistent metadata transaction code outside this header.

## Risks
The caller must serialize access externally; paranoia is only a debug aid. Starvation means the active set is too small or refs are held too long. Failing to call `lc_committed` after persistent writes can leave dirty/pending state inconsistent.

## Test/Build Signals
Tests should cover cache creation sizing, label lookup, LRU recycling, pending-change limits, transaction lock/unlock, stats reporting, and starvation under exhausted entries.

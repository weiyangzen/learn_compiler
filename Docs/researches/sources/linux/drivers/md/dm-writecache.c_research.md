# Research: sources/linux/drivers/md/dm-writecache.c

## Purpose
`dm-writecache.c` implements the device-mapper `writecache` target. It caches writes for an origin block device on either persistent memory or an SSD-like cache device, maintains persistent metadata describing cached blocks, serves reads from cache when present, schedules writeback to origin, and exposes control/status messages.

## Important APIs/Data Structures
- `struct wc_memory_superblock` and `struct wc_memory_entry` define on-cache metadata with magic, version, block size, block count, sequence count, original sector, and per-entry sequence count.
- `struct wc_entry` is the in-memory index entry stored in red-black trees, LRU/writeback lists, and free lists.
- `struct dm_writecache` owns locks, LRU/free/tree indexes, watermarks, timers, workqueues, kthreads, devices, memory map, block geometry, metadata, dirty bitmap, bio set/mempools, dm-io/kcopyd clients, and statistics.
- Constructor/destructor/status callbacks are `writecache_ctr()`, `writecache_dtr()`, and `writecache_status()`.
- I/O callbacks include `writecache_map()`, `writecache_end_io()`, `writecache_map_read()`, `writecache_map_write()`, `writecache_map_flush()`, and `writecache_map_discard()`.
- Writeback and persistence are handled by `writecache_writeback()`, `writecache_flush()`, `writecache_commit_flushed()`, `writecache_disk_flush()`, `writecache_read_metadata()`, and `init_memory()`.
- Control messages include flush, flush_on_suspend, cleaner, and clear_stats processing.

## Control Flow
Construction parses mode `p` or `s`, opens origin and cache devices, validates block size and optional tuning arguments, maps or allocates cache metadata, initializes superblock if empty, computes metadata/data offsets and watermarks, allocates entry indexes, and enables flush/discard capabilities. Reads check the cache tree and either remap to cached data or pass to origin. Writes may update an existing entry, allocate a free cache entry, write around when appropriate, or block/offload under pressure. Flush and FUA paths commit metadata and flush backing devices. Background work and timers trigger writeback based on watermarks, age, cleaner mode, and autocommit thresholds.

## Dependencies
This file depends on device-mapper target APIs, dm-io, dm-kcopyd, `dm-io-tracker`, biosets, mempools, rbtrees, kthreads, workqueues, timers, wait queues, DAX/libnvdimm for pmem mode, persistent memory cache flush/copy APIs, vmalloc, and block-layer flush/discard semantics.

## Integration Points
The target registers as `writecache` with dm callbacks for constructor, destructor, status, postsuspend, resume, message, map, end_io, iterate_devices, and io_hints. It remaps bios to origin or cache devices, uses dm-kcopyd for SSD writeback copying, uses dm-io for metadata/cache I/O, and exposes table/status lines consumed by dmsetup tooling.

## Risks
This target is sensitive to persistence ordering: metadata sequence counts, cache flushes, FUA behavior, and dirty bitmaps must survive crashes without replaying stale data. PMEM hardware error handling depends on architecture support for machine-check-safe copies. Watermarks and free-list handling can block foreground writes if writeback stalls. The code has many mode-specific branches; options valid for pmem can be invalid for SSD and vice versa. Suspend/resume must wait for in-flight bios and writeback to avoid losing dirty data.

## Test/Build Signals
Built when `CONFIG_DM_WRITECACHE` is enabled. Validation should include kernel builds with and without pmem/DAX support, target creation in `s` and `p` modes, invalid optional arguments, read hits/misses, overwrites, flush/FUA/discard, suspend/resume with `flush_on_suspend`, cleaner mode, crash/reload metadata recovery, writeback under low free space, status/message outputs, and error injection for origin/cache I/O.

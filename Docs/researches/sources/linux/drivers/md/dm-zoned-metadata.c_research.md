# Research: sources/linux/drivers/md/dm-zoned-metadata.c

## Purpose

`dm-zoned-metadata.c` owns the persistent and in-memory metadata for the `dm-zoned` target. It discovers zones, validates superblocks, loads chunk-to-zone mappings, caches metadata blocks, maintains block-validity bitmaps, allocates and frees zones, coordinates with reclaim, and flushes metadata through a two-set logged update protocol.

## Important APIs/Data Structures

- `struct dmz_super` is the on-disk superblock containing magic, version, generation, metadata sizes, chunk count, UUIDs, and CRC.
- `struct dmz_map` maps a chunk to a data zone and optional buffer zone.
- `struct dmz_mblock` is a cached 4 KiB metadata block tracked by an rbtree, dirty/LRU lists, reference count, page, and state bits.
- `struct dmz_metadata` is the central state object: devices, geometry, zone xarray, superblock sets, metadata block cache, locks, mapped/unmapped zone lists, reserved sequential zones, and wait queues.
- Constructor/destructor: `dmz_ctr_metadata()` and `dmz_dtr_metadata()`.
- Locking API: `dmz_lock_map()`, `dmz_lock_metadata()`, `dmz_lock_flush()`, with matching unlock functions.
- Mapping API: `dmz_get_chunk_mapping()`, `dmz_put_chunk_mapping()`, `dmz_get_chunk_buffer()`, `dmz_map_zone()`, `dmz_unmap_zone()`.
- Allocation/reclaim API: `dmz_alloc_zone()`, `dmz_free_zone()`, `dmz_lock_zone_reclaim()`, `dmz_get_zone_for_reclaim()`.
- Validity bitmap API: `dmz_validate_blocks()`, `dmz_invalidate_blocks()`, `dmz_block_valid()`, `dmz_first_valid_block()`, `dmz_copy_valid_blocks()`, and `dmz_merge_valid_blocks()`.

## Control Flow

Initialization starts in `dmz_ctr_metadata()`, which allocates `struct dmz_metadata`, initializes locks/lists, discovers zones through `dmz_init_zones()`, loads and checks superblocks through `dmz_load_sb()`, marks metadata zones, loads the chunk mapping table through `dmz_load_mapping()`, and registers a metadata-block shrinker.

Zone discovery uses `blkdev_report_zones()` for zoned devices and `dmz_emulate_zones()` for the regular cache device in multi-device configurations. Each zone becomes a `struct dm_zone` in the xarray. Zone flags distinguish random, sequential, cache, metadata, data, buffer, reserved, offline, and read-only states.

Superblock loading reads primary and secondary sets, validates magic, version, CRC, generation, location, label, and UUIDs, and can recover an invalid set from the other set. Metadata flushing takes a write lock, splices dirty mblocks, writes them to the secondary set as a log, validates that log by writing its superblock, writes the same blocks in place to the primary set, then advances the primary superblock generation.

Chunk mapping lookup is serialized by `map_lock`. `dmz_get_chunk_mapping()` returns an active zone for an existing chunk, allocates a random/cache zone for new writes, waits if reclaim owns the zone, and handles sequential write-error repair. `dmz_put_chunk_mapping()` deactivates the data zone and opportunistically unmaps/free zones whose validity weight reached zero. Buffered writes use `dmz_get_chunk_buffer()` to allocate and link a random/cache buffer zone.

Block validity is represented by metadata bitmap blocks. Writes validate ranges, overwrites/discards invalidate ranges, reads ask whether a block is valid, and reclaim copies or merges bitmaps when moving data.

## Dependencies

This file depends on declarations and shared structures in `dm-zoned.h`. It calls `dmz_bdev_is_dying()` and `dmz_check_bdev()` from `dm-zoned-target.c`, schedules reclaim via `dmz_schedule_reclaim()` from `dm-zoned-reclaim.c`, and uses block-layer operations including zone reports, zone reset, flush, and bio submission. It also uses kernel CRC, xarray, rbtree, shrinker, waitqueue, page, bio, and UUID helpers.

## Integration Points

`dm-zoned-target.c` relies on metadata lookup and validity APIs for every bio. `dm-zoned-reclaim.c` relies on reclaim selection, bitmap copy/merge, zone allocation, and flush locking. `dm-zoned.h` exposes the subset used by those files and embeds `struct dm_zone`/`struct dmz_dev` state. The metadata constructor receives the device array prepared by target construction, and each `dmz_dev` receives back-pointers to metadata and reclaim state.

## Risks

Metadata consistency is the main risk. Dirty mblocks must remain stable while logging and primary updates are written, and failure paths must restore dirty lists so later flushes can retry. Zone list membership and flags must match chunk map entries; a stale `bzone` link or wrong `DMZ_BUF`/`DMZ_DATA` state can corrupt reads or reclaim. Sequential write errors are repaired by checking the real write pointer and invalidating blocks beyond it, but this depends on accurate zone reporting. Multi-device metadata version and UUID checks are strict; mismatched devices should fail assembly rather than silently combine incompatible media.

## Test/Build Signals

This file builds as part of the `dm-zoned` target. Runtime signals include metadata version and device geometry logs from `dmz_ctr_metadata()`, warnings for invalid metadata blocks or zone weights, and errors for invalid superblocks, mapping entries, zone reports, and zone resets. High-value tests include superblock recovery, dirty metadata flush interruption, read/write/discard validity transitions, unaligned sequential writes that allocate buffers, reclaim interacting with active zones, and multi-device assembly with mismatched zone size or UUID metadata.

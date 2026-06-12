# Research: sources/linux/drivers/md/dm-zoned-target.c

## Purpose

`dm-zoned-target.c` implements the Device Mapper `"zoned"` target. It exposes zoned media as a regular drive-managed block device by mapping logical chunks to zones, serializing I/O per chunk, buffering unaligned sequential writes, maintaining metadata, flushing metadata periodically, and running background reclaim.

## Important APIs/Data Structures

- `struct dmz_bioctx` is per-bio target context containing the backing device, active zone, original bio, and completion refcount.
- `struct dm_chunk_work` serializes bios for one logical chunk through a work item, refcount, target pointer, chunk number, and `bio_list`.
- `struct dmz_target` owns DM devices, `struct dmz_dev` descriptors, metadata, radix tree of active chunk work, bio set for cloned bios, and delayed flush work.
- Target callbacks include `dmz_ctr()`, `dmz_dtr()`, `dmz_map()`, `dmz_io_hints()`, `dmz_prepare_ioctl()`, `dmz_suspend()`, `dmz_resume()`, `dmz_iterate_devices()`, `dmz_status()`, and `dmz_message()`.
- Health APIs exported to metadata/reclaim are `dmz_bdev_is_dying()` and `dmz_check_bdev()`.

## Control Flow

Construction parses one or more backing devices. A single-device target must use a zoned device. A multi-device target requires device 0 to be regular cache media and the remaining devices to be zoned with matching zone sizes. `dmz_ctr()` initializes metadata, sets target limits and per-io data size, creates the clone bioset, chunk workqueue, metadata flush workqueue, and reclaim workers. The exposed target size is the number of metadata chunks times zone size.

`dmz_map()` validates block alignment, handles empty flush bios by queueing them to the flush worker, splits bios that cross zone boundaries with `dm_accept_partial_bio()`, and queues the bio to per-chunk work. `dmz_queue_chunk_work()` creates or reuses a radix-tree entry for the chunk, appends the bio, and queues work.

`dmz_chunk_work()` processes each chunk's bios serially. `dmz_handle_bio()` locks metadata, obtains the chunk mapping, activates the zone, and dispatches to read, write, discard, or write-zeroes handling. Reads consult validity bitmaps and read from data or buffer zones, zero-filling unmapped/invalid blocks. Writes go directly to random/cache zones or to sequential zones only at the write pointer; unaligned sequential writes are redirected to a buffer zone. Discards and write-zeroes invalidate valid blocks in the data and buffer zones. Completion releases mappings, updates metadata state, and ends the original bio when all clone references complete.

The flush worker periodically calls `dmz_flush_metadata()` and completes queued flush bios. Suspend drains chunk work, stops reclaim, and cancels flush work; resume restarts flush and reclaim.

## Dependencies

The target depends on `dm-zoned.h` for all metadata/reclaim APIs and common structures. It uses DM target registration through `module_dm(zoned)`, DM device acquisition via `dm_get_device()` and `dm_put_device()`, bio cloning, radix trees, workqueues, block-device zone helpers, and queue-limit APIs. It coordinates with `dm-zoned-metadata.c` for mapping/validity and with `dm-zoned-reclaim.c` for free-zone management.

## Integration Points

The target registers as `"zoned"` version 2.0.0 with `DM_TARGET_SINGLETON` and `DM_TARGET_MIXED_ZONED_MODEL`. DM core calls its `map` function for bios, `io_hints` during queue-limit setup, `iterate_devices` for lower-device enumeration, `prepare_ioctl` for ioctl forwarding, and suspend/resume hooks during table transitions. Userspace can inspect status strings and send the `"reclaim"` message.

## Risks

Per-chunk serialization is central; a refcount or radix-tree lifetime bug can allow parallel writes to a chunk or leak work items. `dmz_handle_bio()` currently activates a zone after metadata lookup already activated it, so its matching put path relies on the subsequent `dmz_put_chunk_mapping()` and per-bio completion behavior staying balanced. Sequential write errors are marked on completion and repaired later in metadata, making accurate error propagation important. Flush ordering matters because metadata validity can be dirtied before cloned bios complete. Multi-device validation is strict; accepting a wrong regular/zoned ordering or mismatched zone size would corrupt metadata geometry.

## Test/Build Signals

Build signals include target registration through `module_dm(zoned)` and dependencies on device-mapper, zoned block, and kcopyd support. Runtime logs include target size, metadata initialization failures, chunk-processing debug messages, and device-offline warnings. Good tests include construction with invalid device order, aligned and unaligned writes to sequential chunks, reads from unmapped ranges, discards/write-zeroes, flush bios, suspend/resume, metadata flush failures, manual reclaim messages, and backing-device removal or media-change handling.

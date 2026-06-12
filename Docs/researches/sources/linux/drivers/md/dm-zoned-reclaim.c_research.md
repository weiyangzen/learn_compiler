# Research: sources/linux/drivers/md/dm-zoned-reclaim.c

## Purpose

`dm-zoned-reclaim.c` implements background reclaim for the `dm-zoned` target. It frees scarce random/cache zones by migrating valid blocks into sequential zones, merging buffer zones back into data zones, or moving sequential data into buffer zones so one side can be freed. It keeps the target usable as writes consume random/cache space.

## Important APIs/Data Structures

- `struct dmz_reclaim` contains metadata, an ordered delayed workqueue, a `dm_kcopyd_client`, copy throttle settings, device index, state flags, copy error status, and last access time.
- Public lifecycle APIs are `dmz_ctr_reclaim()`, `dmz_dtr_reclaim()`, `dmz_suspend_reclaim()`, and `dmz_resume_reclaim()`.
- Public activity APIs are `dmz_reclaim_bio_acc()` and `dmz_schedule_reclaim()`.
- Copy helpers include `dmz_reclaim_copy()` and the kcopyd completion callback `dmz_reclaim_kcopy_end()`.
- Reclaim transformations are split into `dmz_reclaim_buf()`, `dmz_reclaim_seq_data()`, `dmz_reclaim_rnd_data()`, and `dmz_reclaim_empty()`.

## Control Flow

`dmz_ctr_reclaim()` creates a reclaim object per device index, creates a kcopyd client, allocates an ordered workqueue, and queues immediate work. `dmz_reclaim_work()` exits if devices are dying, computes the percentage of unmapped cache/random zones, asks `dmz_should_reclaim()` whether work is needed, configures kcopyd throttle according to idle state and free-zone pressure, runs `dmz_do_reclaim()`, checks device health on errors, and reschedules itself.

Candidate selection is delegated to metadata through `dmz_get_zone_for_reclaim()`. If the selected zone is random/cache and empty, it is simply unmapped and freed. If it contains valid data, `dmz_reclaim_rnd_data()` allocates a sequential or fallback random destination, copies valid blocks, copies validity bitmaps, unmaps the old zone, frees it, and remaps the chunk to the new zone. If the selected zone is sequential with a buffer, reclaim either moves buffer blocks into the sequential data zone when possible or merges sequential data into the buffer and remaps the chunk to the buffer.

Copying scans valid bitmap regions with `dmz_first_valid_block()`. Sequential destinations are aligned by zeroing holes up to the next valid block, preserving sequential write constraints. After data movement, metadata updates are done under flush/map locks and followed by `dmz_flush_metadata()`.

## Dependencies

This file depends on `dm-zoned.h` for metadata, zone, device, and exported helper declarations. It uses `dm_kcopyd` for data movement and block-zone zeroout for write-pointer alignment. It calls metadata APIs for allocation, validity bitmap operations, zone mapping, reclaim locking, and metadata flushing. It calls target-side health checks through metadata wrappers.

## Integration Points

`dm-zoned-target.c` creates reclaim workers for every target device, records target activity through `dmz_reclaim_bio_acc()`, exposes a `"reclaim"` target message that calls `dmz_schedule_reclaim()`, and suspends/resumes reclaim with the DM target. `dm-zoned-metadata.c` schedules reclaim before non-reclaim zone allocation and provides candidate selection that avoids active zones. `dmz_deactivate_zone()` in `dm-zoned.h` records bio activity as zones are released.

## Risks

Reclaim must never move active zones; this depends on metadata reclaim locks and zone refcounts being correct. Copy interruption is possible when foreground I/O sets the terminate bit, so callers must unlock reclaim state and retry later. Sequential destination alignment writes zeroes into holes, so incorrect validity bitmap interpretation could write unnecessary data or miss needed data. Metadata updates after data copy must be flushed; otherwise a crash can leave moved data without persistent mapping. Low free-zone thresholds affect workload latency because reclaim can run while the target is busy.

## Test/Build Signals

Build requires the `dm-zoned` target and `dm_kcopyd` support. Runtime signals include debug logs showing reclaim decisions, throttle percentage, selected zones, and errors. Useful tests include sustained random writes until low free-zone thresholds trigger reclaim, manual `"reclaim"` messages, suspend/resume while reclaim is pending, device error during kcopyd copy, reclaim of empty zones, and sequential-zone buffered-write workloads that exercise both buffer-to-data and data-to-buffer paths.

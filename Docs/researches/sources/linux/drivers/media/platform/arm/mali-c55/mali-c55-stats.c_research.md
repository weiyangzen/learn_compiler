# Research: sources/linux/drivers/media/platform/arm/mali-c55/mali-c55-stats.c

## Purpose
`mali-c55-stats.c` implements the Mali-C55 3A statistics metadata capture node. It advertises the statistics metadata format, queues vb2 buffers, starts/stops the media pipeline, reads histogram and metering data from hardware, and completes one stats buffer per frame when called from the core ISR.

## Important APIs/Data Structures
- `metering_space_addrs[]` selects ping or pong metering memory offsets.
- `struct mali_c55_stats` owns the stats video device, vb2 queue, media sink pad, queue mutex, and spinlock-protected buffer list.
- `struct mali_c55_stats_buf` wraps a vb2 buffer with queue linkage, segment count, and failure flag.
- Public functions are `mali_c55_stats_fill_buffer()`, `mali_c55_register_stats()`, and `mali_c55_unregister_stats()`.

## Control Flow
The metadata capture node reports `V4L2_META_FMT_MALI_C55_STATS` with `sizeof(struct mali_c55_stats_buffer)`. Queue setup enforces a single plane large enough for that structure. Queued buffers are put on a spinlock-protected list with payload set.

On stream-on, the code resumes runtime PM, starts the media pipeline, and starts the ISP when all required queues are ready. On SOF interrupt, core calls `mali_c55_stats_fill_buffer()` with the config space that generated the previous frame's stats. The function removes the first queued buffer, stamps sequence/timestamp, copies the 1024-bin histogram and metering-space payload from MMIO with `memcpy_fromio()`, then completes the buffer.

## Dependencies
The file depends on V4L2 metadata video ioctls, media entities, videobuf2 DMA-contig, runtime PM, Mali-C55 config UAPI stats structures, and register offsets from `mali-c55-registers.h`.

## Integration Points
- Core creates a media link from ISP stats source pad to this node.
- Core ISR calls `mali_c55_stats_fill_buffer()` at ISP start after deciding which ping/pong space corresponds to the last completed frame.
- Pipeline readiness requires the stats queue to be streaming.
- Stats stream-on/stream-off may enable or disable ISP streaming through the shared readiness check.

## Risks
- `segments_remaining` and `failed` are initialized but not otherwise used in the visible code, suggesting an unfinished or simplified multi-segment design.
- If no stats buffer is queued at SOF, stats are silently dropped.
- CPU MMIO copies occur in the IRQ thread path and copy the full stats structure minus histogram; this may be latency-sensitive.
- The checked snapshot has a stray blank before `mutex_destroy()` in an error label but no clear syntax issue in this file.
- Stats validity depends on using the correct ping/pong metering space selected by core.

## Test/Build Signals
No build was run for this report. Runtime tests should validate metadata format size, queue setup rejection for small buffers, stream-on pipeline gating, stats buffer completion per frame, timestamp/sequence values, data changing with parameter updates, and stream-off returning queued buffers with error.

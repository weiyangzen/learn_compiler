# Research: sources/linux/fs/f2fs/iostat.c

## Purpose

`iostat.c` implements the runtime side of F2FS I/O accounting when `CONFIG_F2FS_IOSTAT` is enabled. It maintains per-superblock byte/count totals, read folio order counters, periodic trace emission, and bio-level latency tracking for read, synchronous write, and asynchronous write paths.

## Important APIs/data structures

- `iostat_info_seq_show()` exposes current counters through a `seq_file`, grouped as write, read, read-folio-order, and other I/O categories.
- `f2fs_reset_iostat()` clears byte/count snapshots and latency accumulators under `iostat_lock` and `iostat_lat_lock`.
- `f2fs_update_iostat()` increments a specific `enum iostat_type` and folds app read/write aggregate counters. Under compression, it mirrors normal data categories into compressed-data categories when the inode is compressed.
- `f2fs_update_read_folio_count()` records the order of read folios, clamping orders above `NR_PAGE_ORDERS - 1`.
- `iostat_alloc_and_bind_ctx()`, `iostat_update_submit_ctx()` from the header, and `iostat_update_and_unbind_ctx()` wrap `bio->bi_private` with a `struct bio_iostat_ctx` so completion can calculate latency and restore the original private payload.
- Global allocation state is `bio_iostat_ctx_cache` plus `bio_iostat_ctx_pool`, initialized by `f2fs_init_iostat_processing()`.

## Control flow

Counter updates are guarded by `sbi->iostat_enable`. On every successful update, `f2fs_record_iostat()` checks whether `sbi->iostat_next_period` has elapsed. If so, it snapshots byte deltas and read-folio deltas under `iostat_lock`, emits `trace_f2fs_iostat()`, then calls `__record_iostat_latency()` to snapshot, reset, and trace latency data.

Latency flow starts before bio submission: callers allocate and bind a context, then stamp `submit_ts` and `type`. At completion, `iostat_update_and_unbind_ctx()` classifies the bio as `READ_IO`, `WRITE_SYNC_IO`, or `WRITE_ASYNC_IO`, restores `bio->bi_private` to either `sbi` for writes or the post-read context for reads, records the elapsed jiffies in `sbi->iostat_io_lat`, and returns the context to the mempool.

## Dependencies

This file depends on F2FS core types from `f2fs.h`, declarations and structures from `iostat.h`, Linux `seq_file`, bio operation helpers, spinlocks, jiffies/time helpers, mempool/slab allocation, and F2FS tracepoints. Compression-specific counter mirroring depends on `CONFIG_F2FS_FS_COMPRESSION` and `f2fs_compressed_file()`.

## Integration points

The node read path in `node.c` calls `f2fs_update_iostat(..., FS_NODE_READ_IO, F2FS_BLKSIZE)`. Broader data, segment, metadata, discard, flush, and zone-reset paths integrate through the public update APIs declared in `iostat.h`. The bio context helpers sit on the low-level I/O path and must preserve `bio->bi_private` ownership for post-read processing and write completion callbacks.

## Risks

- `iostat_update_and_unbind_ctx()` assumes `bio->bi_private` is a valid `bio_iostat_ctx`; mismatched binding would corrupt completion-private state.
- `submit_ts` defaults to zero until `iostat_update_submit_ctx()` runs, so missing submit stamping would inflate latency.
- Latency buckets use `enum page_type`; invalid page types only warn and drop the latency sample.
- Periodic tracing resets latency accumulators, so consumers should treat trace output as per-period samples rather than lifetime totals.
- The mempool is expected never to fail after initialization, so init failure paths must prevent any later binding attempts.

## Test/build signals

Build coverage requires `CONFIG_F2FS_IOSTAT=y`; otherwise `iostat.h` compiles stub implementations and this C file is not part of the active feature surface. Useful runtime signals are `trace_f2fs_iostat`, `trace_f2fs_iostat_latency`, and the `iostat_info_seq_show()` output. Focused tests should toggle `sbi->iostat_enable`, verify aggregate and compressed counters, exercise read/write bio completion, and confirm post-read context restoration.

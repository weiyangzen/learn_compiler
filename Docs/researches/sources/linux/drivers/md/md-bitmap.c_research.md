# Research: sources/linux/drivers/md/md-bitmap.c

## Purpose

`md-bitmap.c` implements the classic MD write-intent bitmap backend registered as bitmap submodule `ID_BITMAP`, plus a `none` bitmap backend. It tracks dirty/resync-needed array regions so recovery can skip clean regions after failures, supports internal metadata-adjacent bitmaps and optional file-backed bitmaps, and provides the clustered bitmap slot operations used by `md-cluster.c`.

The implementation keeps an in-memory two-level bitmap of 16-bit counters and mirrors durable dirty bits into bitmap storage. Counter high bits encode `NEEDED_MASK` and `RESYNC_MASK`, while the low 14 bits count in-flight writes plus the on-disk bit.

## Important APIs/Data Structures

- `struct bitmap_page` stores one page of in-memory counters, a `hijacked` fallback when allocation fails, a `pending` cleanup marker, and dirty counter count.
- `struct bitmap` owns `struct bitmap_counts`, `struct bitmap_storage`, event bookkeeping, write-behind counters, wait queues, sysfs state, and `cluster_slot`.
- `struct bitmap_storage` abstracts either an external file or internal bitmap pages near MD superblocks, including `sb_page`, `filemap`, per-page attributes, and total byte/page counts.
- `bitmap_ops` fills `struct bitmap_operations` with create/load/destroy, write/discard, sync, resize, flush, stats, clustered slot copy, and sysfs group hooks.
- `bitmap_none_ops` is the disabled backend exposed as `ID_BITMAP_NONE`.
- `md_bitmap_init()` allocates workqueue `md_bitmap` and registers both bitmap submodules; `md_bitmap_exit()` unregisters them.

## Control Flow

Creation starts in `bitmap_create()`, which calls `__bitmap_create()`. That validates unsupported journal/file combinations, allocates `struct bitmap`, reads or creates the bitmap superblock with `md_bitmap_read_sb()` or `md_bitmap_new_disk_sb()`, then calls `__bitmap_resize(..., init=true)` to allocate counter pages and bitmap storage. `bitmap_load()` then creates serial pools, loads clustered peer bitmaps when needed, clears stale in-memory sync state, initializes counters from disk via `md_bitmap_init_from_disk()`, clears `BITMAP_STALE`, schedules recovery, and updates the bitmap superblock.

Write tracking is split between `bitmap_start_write()` and `bitmap_end_write()`. Start-write locates counters with `md_bitmap_get_counter()`, sets the durable bitmap bit with `md_bitmap_file_set_bit()` when a clean chunk is first dirtied, increments counters, and waits on `overflow_wait` if the counter is saturated. End-write updates `events_cleared`, marks degraded writes as `NEEDED_MASK`, decrements counters, and marks low-count pages pending for daemon cleanup.

Daemon cleanup runs through `bitmap_daemon_work()`. It promotes pending file pages to `BITMAP_PAGE_NEEDWRITE`, updates events-cleared when needed, walks pending counter pages, clears counters and disk bits when safe, writes eligible pages, and resets the MD thread timeout depending on whether dirty work remains. `bitmap_flush()` drives the daemon repeatedly and writes the superblock for stop/sync paths.

Resync control uses `bitmap_start_sync()`, `bitmap_end_sync()`, `bitmap_close_sync()`, and `bitmap_cond_end_sync()`. Start-sync reports whole page-sized ranges and converts `NEEDED_MASK` to `RESYNC_MASK` on non-degraded arrays. End/close-sync clears active resync bits and restores needed bits when aborted. Conditional end-sync periodically records progress into MD metadata.

Cluster support uses `bitmap_get_from_slot()`, `bitmap_copy_from_slot()`, `bitmap_sync_with_cluster()`, `bitmap_set_pages()`, and `md_bitmap_free()` so another node's bitmap slot can be loaded, merged into the local bitmap, optionally cleared, and freed.

## Dependencies

The file depends on MD core types and helpers from `md.h`, the public bitmap interface in `md-bitmap.h`, and cluster setup/stop declarations from `md-cluster.h`. It uses block layer APIs (`sync_page_io`, `md_write_metadata`, `submit_bh`, queue work), VFS/page-buffer APIs for file-backed bitmaps, sysfs helpers for bitmap attributes, and MD recovery/metadata flags such as `MD_RECOVERY_NEEDED`, `MD_SB_CHANGE_CLEAN`, `MD_HAS_JOURNAL`, and `MD_ARRAY_FIRST_USE`.

## Integration Points

- MD personality I/O paths call bitmap operations through `mddev->bitmap_ops` for `start_write`, `end_write`, `unplug`, `daemon_work`, and sync callbacks.
- Sysfs exposes `bitmap/location`, `space`, `time_base`, `backlog`, `chunksize`, `metadata`, `can_clear`, and `max_backlog_used`.
- Cluster MD calls slot APIs to gather remote bitmap bits, synchronize remote resync ranges, and resize peer bitmap page counts.
- Internal bitmap I/O writes pages to each active non-faulty rdev near metadata; file-backed bitmap I/O maps file blocks once and later bypasses the filesystem through buffer heads.
- Recovery progress is integrated through `mddev->resync_offset`, `curr_resync_completed`, `recovery` flags, `recovery_wait`, and MD thread wakeups.

## Risks

- Counter state is compact and lock-sensitive; incorrect transitions can lose dirty bits or force unnecessary full resync.
- Bitmap I/O ordering matters: dirty pages are flushed before array writes on unplug, and daemon writes must not outrun superblock updates.
- File-backed mode depends on stable `bmap()` results after `vfs_fsync()` and bypasses page cache, so filesystem movement or short files are hazardous.
- Cluster slot math combines bitmap page counts, superblock offsets, and `cluster_slot`; off-by-one errors can corrupt another node's bitmap area.
- The hijacked counter fallback changes granularity when memory allocation fails and is explicitly disabled for clustered preallocation.
- Error handling intentionally marks `BITMAP_STALE` and may force full recovery; missing these transitions risks trusting stale state.

## Test/Build Signals

- Requires `CONFIG_MD_BITMAP` for `md_bitmap_init()`/`md_bitmap_exit()` to be active.
- Build coverage should include both internal bitmap and `CONFIG_MD_BITMAP_FILE` paths because file-backed helpers compile to stubs otherwise.
- Runtime signals include sysfs bitmap attributes, `pr_warn` messages for stale/out-of-date bitmap files, bitmap write errors, and cluster setup failures.
- Functional tests should cover create/load, degraded write marking, daemon clearing, resize, discard aliases, write-behind counters, stale superblock recovery, and clustered slot copy/clear.

# Research: sources/linux/mm/compaction.c

## Purpose

`compaction.c` implements memory compaction for reducing external fragmentation and helping high-order allocations. It isolates movable pages from lower PFNs, isolates free pages from higher PFNs, migrates data toward the free scanner, and exposes direct, manual, and background compaction entry points.

## Important APIs/Data Structures

- Exported or externally used APIs include `isolate_freepages_range()`, `isolate_migratepages_range()`, `compaction_defer_reset()`, `compaction_suitable()`, `compaction_zonelist_suitable()`, `try_to_compact_pages()`, `wakeup_kcompactd()`, `kcompactd_run()`, and `kcompactd_stop()`.
- `struct compact_control` is the central state object: target zone/order, scan PFNs, migrate/free page lists, mode, flags, counters, GFP mask, and allocation flags.
- `struct capture_control` lets direct compaction capture a freed page for the allocating task.
- Per-zone state includes cached migrate/free PFNs, skip hints, defer counters, and kcompactd request fields.
- Sysctls include `compact_memory`, `compaction_proactiveness`, `extfrag_threshold`, and `compact_unevictable_allowed`.

## Control Flow

Free-page isolation starts from the high end of a zone or from freelist fast searches. `isolate_freepages_block()` removes buddy pages into per-order private lists, while `isolate_freepages_range()` provides strict isolation for contiguous range users such as CMA.

Migrate-page isolation scans pageblocks from the low end. `isolate_migratepages_block()` rejects unsuitable pages, handles huge pages and movable non-LRU pages, checks LRU, dirty, writeback, mapping, and unevictable constraints, then moves isolated folios to `cc->migratepages`. Skip hints and cached PFNs avoid repeatedly scanning pageblocks that recently failed.

`compact_zone()` initializes scanner state, checks suitability, then loops while `compact_finished()` asks it to continue. Each iteration isolates migrate pages, migrates them using `migrate_pages()` with `compaction_alloc()` and `compaction_free()` callbacks backed by isolated free pages, drains LRU or per-CPU free lists when useful, and exits on success, scanner meeting, contention, signal, or unsuitability. Direct compaction enters through `try_to_compact_pages()` and iterates the allocation zonelist. Manual compaction uses `compact_nodes()` or per-node sysfs. Background compaction is handled by one `kcompactd` thread per memory node and is woken for high-order requests or proactive fragmentation-score thresholds.

## Dependencies

The file depends on page migration, page isolation, buddy allocator internals, LRU locking, memcg/lruvec state, cpusets, kthreads, freezer support, sysctl/sysfs registration, PSI accounting, VM event counters, and compaction tracepoints. It shares strict free-page isolation with CMA when `CONFIG_CMA` is enabled.

## Integration Points

The page allocator calls `try_to_compact_pages()` after high-order allocation failures and can wake `kcompactd`. CMA and contiguous allocation paths use strict isolation helpers. Node devices expose `compact` when sysfs and NUMA are enabled. `/proc/sys/vm` controls manual compaction and tuning. Reclaim and kswapd interact through skip-hint reset and proactive compaction backoff.

## Risks

Compaction operates under heavy concurrency with page allocation, freeing, reclaim, migration, memcg movement, and memory hotplug; many checks are intentionally racy but conservative. Skip hints can reduce wasted work but may delay revisiting a block until reset. Async compaction aborts on contention and may skip dirty/writeback pages, so success is opportunistic. High-order or huge pages can be skipped to avoid useless migration. Mis-tuned proactive compaction can waste CPU or fail to lower fragmentation when kswapd or memory pressure is active.

## Test/Build Signals

Build signals include `CONFIG_COMPACTION`, optional `CONFIG_CMA`, `CONFIG_SYSFS`, `CONFIG_NUMA`, and generated compaction tracepoints. Runtime signals include VM counters such as `COMPACTISOLATED`, `COMPACTMIGRATE_SCANNED`, `COMPACTFREE_SCANNED`, and `KCOMPACTD_*`, tracepoints for begin/end/isolation/migration, successful high-order allocation after compaction, sysctl-triggered compaction, per-node compact sysfs writes, and kcompactd thread lifecycle during node hotplug.

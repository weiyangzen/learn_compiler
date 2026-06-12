# Research: sources/linux/fs/ubifs/gc.c

## Purpose
`gc.c` implements UBIFS out-of-place garbage collection for both data and index logical eraseblocks (LEBs). Data LEB GC scans a dirty LEB, filters obsolete nodes through the TNC, sorts live nodes for locality, rewrites them through the GC journal head, and frees or retains the source LEB. Index LEB GC dirties matching index nodes in the TNC and defers physical reuse until a later commit, preserving recovery correctness.

## Important APIs and Data Structures
- `ubifs_garbage_collect()` is the main GC entry point. It returns a freed LEB number, `-EAGAIN` when commit is needed, `-ENOSPC` when no progress can be made, or another negative error.
- `ubifs_garbage_collect_leb()` handles one selected `struct ubifs_lprops`, distinguishes freeable, index, and data LEBs, and returns `LEB_FREED`, `LEB_RETAINED`, or `LEB_FREED_IDX`.
- `switch_gc_head()` moves the GC journal head to `c->gc_lnum`, syncs the current GC write-buffer, unmaps the retained LEB, logs a new GC bud, and seeks `c->jheads[GCHD].wbuf`.
- `sort_nodes()`, `data_nodes_cmp()`, and `nondata_nodes_cmp()` filter `struct ubifs_scan_node` entries and order live data, inode, dent, and xent nodes for better read locality.
- `move_nodes()` and `move_node()` write live nodes through `struct ubifs_wbuf`, update authentication hashes when enabled, and replace old TNC locations with new LEB:offset pairs.
- `ubifs_gc_start_commit()`, `ubifs_gc_end_commit()`, `ubifs_destroy_idx_gc()`, and `ubifs_get_idx_gc_leb()` manage `c->idx_gc`, a list of `struct ubifs_gced_idx_leb` entries that are freed only after commit safety points.

## Control flow
GC first checks whether a commit should happen and locks the GC head write-buffer. `ubifs_find_dirty_leb()` supplies a candidate lprops entry, preferring empty/freeable LEBs when available. `ubifs_garbage_collect_leb()` then either unmaps fully freeable data LEBs, marks index nodes dirty and queues them in `c->idx_gc`, or scans and moves live data/non-data nodes to the GC head.

For data LEBs, `move_nodes()` lazily switches the GC head on first use, calls `sort_nodes()`, then repeatedly fills the current GC head by moving data nodes in block order and non-data nodes in inode/hash order. When authentication is active, it appends an auth node after moved nodes and accounts that node as dirty. If nodes remain and the head cannot fit them, it switches to another retained GC LEB and continues.

The outer `ubifs_garbage_collect()` loop tracks progress using before/after free space in the GC head. It soft-limits iterations when index LEBs were GC'd and hard-limits total LEB moves. It tunes `min_space` between `dead_wm` and `dark_wm` when retained LEBs do not make progress, returns immediately on a ready data LEB, and asks for commit when index LEBs or journal limits prevent immediate reuse.

Commit integration is split: start-commit unmaps non-index freeable LEBs, marks existing `idx_gc` entries as unmap-ready, and records freeable index LEBs; end-commit unmaps those index LEBs and updates lprops so they can be reused.

## Dependencies
- Uses scan/TNC helpers: `ubifs_scan()`, `ubifs_scan_destroy()`, `ubifs_tnc_has_node()`, `ubifs_tnc_replace()`, and `ubifs_dirty_idx_node()`.
- Uses journal/log I/O: `ubifs_wbuf_sync_nolock()`, `ubifs_wbuf_seek_nolock()`, `ubifs_wbuf_write_nolock()`, and `ubifs_add_bud_to_log()`.
- Uses lprops and allocation helpers: `ubifs_find_dirty_leb()`, `ubifs_change_one_lp()`, `ubifs_return_leb()`, `ubifs_fast_find_freeable()`, and `ubifs_fast_find_frdi_idx()`.
- Uses low-level UBI wrappers from `io.c`: `ubifs_leb_unmap()` and related read/write error handling.
- Optional authentication depends on `ubifs_shash_update()`, `ubifs_prepare_auth_node()`, and `ubifs_auth_node_sz()`.

## Integration points
- Called by journal reservation code when `ubifs_find_free_space()` cannot supply space for a journal head.
- Cooperates with commit: `-EAGAIN` signals callers to run commit, while `ubifs_gc_start_commit()` and `ubifs_gc_end_commit()` complete deferred index LEB reuse.
- Updates lprops and global counters, which feed space budgeting, fast-find lists/heaps, and mount-time accounting.
- Updates `c->gced_lnum` and `c->gc_seq` with memory barriers so TNC lookup races can detect concurrent GC movement.
- Keeps non-GC write-buffers synchronized before unmapping source LEBs to avoid losing nodes that obsolete data in the collected LEB after an unclean reboot.

## Risks
- Recovery safety depends on syncing write-buffers before unmapping freeable data LEBs and on delaying index LEB unmaps until after commit.
- Incorrect node filtering or TNC replacement can either resurrect obsolete nodes or lose live nodes.
- GC can legitimately return repeated `-EAGAIN` near full or mis-budgeted filesystems; callers must cap retries.
- Auth-node sizing is subtracted from GC-head space, so authentication paths must remain aligned with journal hashing and dirty accounting.
- The copied source has visible duplicate lines in a few spots, making careful review important when patching around error paths.

## Test/build signals
- Compile coverage should include UBIFS with GC, journal, lprops, and authentication configurations.
- Runtime signals include UBIFS debug checks for node order, lprops consistency, and TNC races after GC.
- Stress tests should cover full filesystems, repeated commit/GC loops, power-cut recovery, index-heavy workloads, and authenticated mounts.
- Error-path tests should verify `-EAGAIN`, `-ENOSPC`, read-only transition on I/O failure, and retained `c->gc_lnum` behavior.

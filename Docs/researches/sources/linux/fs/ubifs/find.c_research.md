# Research: sources/linux/fs/ubifs/find.c

## Purpose

`find.c` selects logical eraseblocks (LEBs) for garbage collection, data allocation, index allocation, and index in-the-gaps reuse. It uses in-memory lprops heaps/lists for fast choices and falls back to LPT scans when useful candidates are not resident.

## Important APIs/Data Structures

- `struct scan_data`: callback state for LPT scans, carrying minimum space, whether free LEBs may be picked, chosen LEB number, and whether index LEBs are excluded.
- Candidate classification helper:
  - `valuable()`: decides whether scanned lprops should be added to in-memory category structures.
- Public APIs:
  - `ubifs_find_dirty_leb()`.
  - `ubifs_find_free_space()`.
  - `ubifs_find_free_leb_for_idx()`.
  - `ubifs_save_dirty_idx_lnums()`.
  - `ubifs_find_dirty_idx_leb()`.
- Scan callbacks/helpers:
  - `scan_for_dirty_cb()` / `scan_for_dirty()`.
  - `scan_for_free_cb()` / `do_find_free_space()`.
  - `scan_for_idx_cb()` / `scan_for_leb_for_idx()`.
  - `scan_dirty_idx_cb()` / `find_dirty_idx_leb()`.
  - `find_dirtiest_idx_leb()`, `get_idx_gc_leb()`.

## Control Flow

`ubifs_find_dirty_leb()` is used by garbage collection. It locks lprops, optionally tries empty/freeable LEBs when `pick_free` permits and index reservations allow it, compares dirty and dirty-index heaps, then falls back to `scan_for_dirty()`. The selected lprops are marked `LPROPS_TAKEN` with `ubifs_change_lp()` and copied to the caller.

`ubifs_find_free_space()` searches for a data LEB with at least `min_space` free bytes. It decides whether empty LEBs are available without stealing space reserved for the index, temporarily increments `taken_empty_lebs` when racing with lprops updates, calls `do_find_free_space()`, marks the result taken, computes the write offset as `leb_size - free`, and unmaps fully empty/freeable LEBs before returning them.

`ubifs_find_free_leb_for_idx()` allocates an empty or freeable LEB for index commit. It prefers fast empty/freeable lookup, may scan the LPT, marks the LEB as `LPROPS_TAKEN | LPROPS_INDEX`, sets free/dirty to represent an empty index LEB, and unmaps it. On unmap failure, it clears the taken/index flags.

`ubifs_save_dirty_idx_lnums()` snapshots the dirty-index heap at commit time, sorts by free+dirty space, and stores LEB numbers in `c->dirty_idx.arr` for later in-the-gaps selection.

`ubifs_find_dirty_idx_leb()` tries three strategies in order: use the saved dirtiest index array, scan in-memory/LPT index lprops, then consume an index LEB pending trivial GC. Returned LEBs are marked taken.

## Dependencies

- Uses LPT/lprops APIs: `ubifs_get_lprops()`, `ubifs_release_lprops()`, `ubifs_change_lp()`, `ubifs_change_one_lp()`, `ubifs_lpt_scan_nolock()`, `ubifs_lpt_lookup()`, `ubifs_lpt_lookup_dirty()`, and fast find helpers.
- Uses global space state guarded by `c->space_lock`, especially `c->lst`, `c->bi.min_idx_lebs`, `c->idx_gc_cnt`, and `c->freeable_cnt`.
- Uses Linux `sort()` for dirty index LEB ordering.
- Uses UBI eraseblock unmap through `ubifs_leb_unmap()` when returning empty/freeable LEBs for writing.
- Uses debug logging through `dbg_find()` and assertions.

## Integration Points

- Garbage collection calls `ubifs_find_dirty_leb()` to choose reclaim targets.
- Journal/data allocation calls `ubifs_find_free_space()` to find writable data LEBs and offsets.
- Commit/index code calls `ubifs_find_free_leb_for_idx()`, `ubifs_save_dirty_idx_lnums()`, and `ubifs_find_dirty_idx_leb()` during index writing and in-the-gaps placement.
- Budgeting depends on the same reservation counters that this file consults and temporarily adjusts.
- LPT lazy loading means this file is both a consumer of in-memory categories and a trigger for pulling more lprops into memory.

## Risks

- Incorrect handling of `LPROPS_TAKEN` can allocate the same LEB concurrently to multiple subsystems.
- Empty LEB selection must respect index reservations; otherwise data allocation can starve commit/index writes.
- `taken_empty_lebs` is temporarily adjusted across a lock release. The code expects short-lived pessimism only; missed decrement would poison budgeting.
- Free+dirty LEBs are excluded for normal data allocation because write buffers may still make obsolete data unsafe to overwrite. Relaxing that rule risks data loss.
- Index allocation assumes returned LEBs are empty and unmapped; unmap failure rollback must stay correct.
- Saved dirty index arrays contain LEB numbers after pointer replacement; consumers must not treat them as lprops pointers.

## Test/Build Signals

- Space-allocation tests should exercise empty, free, dirty, dirty-index, freeable, and uncategorized lprops categories.
- Low-space and index-heavy workloads should verify that data allocation does not consume index-reserved empty LEBs.
- Commit tests should cover dirty-index snapshot sorting and subsequent `ubifs_find_dirty_idx_leb()` reuse.
- Recovery/unclean-unmount tests should verify that empty/freeable LEBs are unmapped before being reused.
- Debug logging under `dbg_find()` should show selected LEBs with expected free/dirty/flag values during GC and commit stress.

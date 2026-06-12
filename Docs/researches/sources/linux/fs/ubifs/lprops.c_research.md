# Research: sources/linux/fs/ubifs/lprops.c

## Purpose
`lprops.c` manages UBIFS logical eraseblock properties and their categories. It maintains fast lookup structures for empty, freeable, dirty, dirty-index, free, and uncategorized LEBs, updates global space statistics, supports copy-on-write LPT updates, and provides debug verification by scanning media and comparing calculated accounting with lprops.

## Important APIs and Data Structures
- `struct ubifs_lprops` records per-LEB `lnum`, `free`, `dirty`, `flags`, heap position, and list linkage.
- `struct ubifs_lpt_heap` stores category heaps for `LPROPS_DIRTY`, `LPROPS_DIRTY_IDX`, and `LPROPS_FREE`.
- Category/list APIs include `ubifs_add_to_cat()`, `ubifs_remove_from_cat()`, `ubifs_replace_cat()`, and `ubifs_ensure_cat()`.
- `ubifs_categorize_lprops()` classifies a LEB based on `LPROPS_TAKEN`, `LPROPS_INDEX`, free space, dirty space, `dead_wm`, and minimum index-node size.
- `ubifs_change_lp()`, `ubifs_change_one_lp()`, and `ubifs_update_one_lp()` are the mutation APIs for lprops and global `c->lst` accounting.
- `ubifs_get_lp_stats()` and `ubifs_read_one_lp()` expose snapshot/read helpers.
- Fast find APIs include `ubifs_fast_find_free()`, `ubifs_fast_find_empty()`, `ubifs_fast_find_freeable()`, and `ubifs_fast_find_frdi_idx()`.
- Debug APIs include `dbg_check_cats()`, `dbg_check_heap()`, `scan_check_cb()`, and `dbg_check_lprops()`.

## Control flow
When a LEB's free, dirty, or flag state changes, callers enter through `ubifs_change_lp()` or wrappers. The function ensures it has a dirty copy of the lprops through the LPT copy-on-write path, removes old contributions from global space counters, applies requested changes with 8-byte alignment, updates empty/index/taken counters, recomputes used/dead/dark totals for non-index LEBs, changes the LEB category, adjusts `idx_gc_cnt`, and returns the possibly new lprops pointer.

Category maintenance uses max-heaps for categories where callers need the best LEB by free or dirty space. If a heap is full, a new better candidate can evict a bottom-half heap element to `uncat_list`; otherwise the candidate remains uncategorized. List-backed categories hold empty LEBs, freeable data LEBs, free-dirty index LEBs, and uncategorized entries.

Fast find calls assume `lp_mutex` is held and return the first list entry or heap root after asserting category invariants. Debug checking validates list and heap membership, freeable counts, `idx_gc` count, and heap positions. Full lprops checking syncs write-buffers, scans every main-area LEB, asks TNC whether scanned nodes are live, recalculates free/dirty/index accounting, and compares totals against `c->lst`.

## Dependencies
- Uses LPT lookup and scan APIs: `ubifs_lpt_lookup()`, `ubifs_lpt_lookup_dirty()`, and `ubifs_lpt_scan_nolock()`.
- Uses scan/TNC APIs for debug verification: `ubifs_scan()`, `ubifs_scan_destroy()`, and `ubifs_tnc_has_node()`.
- Uses write-buffer sync from `io.c` before media-wide debug scans.
- Cooperates with GC and commit through category functions and `idx_gc_cnt`.
- Uses UBIFS space constants and watermarks such as `dead_wm`, `dark_wm`, `min_idx_node_sz`, `leb_size`, and `main_first`.
- Protected by `lp_mutex` for lprops mutation/read paths and `space_lock` for global accounting updates.

## Integration points
- Journal allocation and GC rely on category heaps/lists to find free, dirty, empty, freeable, and index-freeable LEBs quickly.
- Commit and LPT copy-on-write call `ubifs_replace_cat()` when pnodes and lprops are copied.
- Space budgeting reads `c->lst` totals maintained here to decide whether operations can proceed.
- GC updates lprops after moving or unmapping LEBs and uses `idx_gc_cnt` to coordinate deferred index LEB reuse.
- Debug and recovery workflows use `dbg_check_lprops()` to catch mismatches between media, TNC, and lprops accounting.

## Risks
- `ubifs_change_lp()` is the only intended mutation point; bypassing it can desynchronize heaps/lists and global accounting.
- Heap-full behavior intentionally drops some candidates to `uncat_list`, so callers needing the absolute best LEB must tolerate approximate fast finds or perform broader scans elsewhere.
- Dead/dark space accounting applies only to non-index LEBs and is sensitive to watermarks and 8-byte alignment.
- Copy-on-write LPT updates can change lprops pointers; callers must use the returned pointer and category replacement helpers.
- Full debug scans skip or adjust some empty/freeable cases after unclean unmount, so checks must preserve recovery exceptions.

## Test/build signals
- Build coverage should include UBIFS debug-check configurations because the lower half of this file is debug-only behavior.
- Unit-style tests should exercise category transitions among empty, freeable, dirty, dirty-index, free, free-dirty-index, taken, and uncategorized.
- Stress tests should update lprops under GC, commit, LPT copy-on-write, and near-full heap conditions.
- Debug runs should enable lprops checks, force write-buffer sync, scan media, and compare `c->lst` totals, heap membership, freeable counts, and `idx_gc_cnt`.

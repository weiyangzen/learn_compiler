# Research: sources/linux/fs/ubifs/budget.c

## Purpose
`budget.c` implements UBIFS space budgeting. It reserves pessimistic flash space for pending data, dirty data, and index growth so that dirty pages, inodes, dentries, and znodes can later be written safely even with compression uncertainty and eraseblock fragmentation.

## Important APIs/data structures
Important functions include `ubifs_calc_min_idx_lebs()`, `ubifs_calc_available()`, `ubifs_budget_space()`, `ubifs_release_budget()`, `ubifs_convert_page_budget()`, `ubifs_release_dirty_inode_budget()`, `ubifs_reported_space()`, `ubifs_get_free_space_nolock()`, and `ubifs_get_free_space()`. Core state is in `struct ubifs_info`, especially `bi.idx_growth`, `bi.data_growth`, `bi.dd_growth`, `bi.uncommitted_idx`, `bi.min_idx_lebs`, `bi.nospace`, `bi.nospace_rp`, `lst`, `freeable_cnt`, `idx_gc_cnt`, `jhead_cnt`, reserved-pool fields, and `space_lock`.

## Control flow
`ubifs_budget_space()` validates request bounds, calculates index/data/dirty-data growth, adds growth to budgeting state under `space_lock`, and calls `do_budget_space()`. That function reserves enough LEBs for a tripled consolidated index, computes available space after GC/journal/deletion/dark-space reservations, checks outstanding liability, and enforces reserved-pool access. If space is unavailable and the request is not fast, `make_free_space()` tries writeback, garbage collection, and commit up to a fixed retry count before returning `-ENOSPC`.

Releasing a budget subtracts growth, moves index growth to `uncommitted_idx`, clears no-space flags, and recalculates minimum index LEBs. Page-budget conversion moves a new-page reservation into dirty-data reservation. Free-space reporting converts raw available space into user-visible bytes after UBIFS node and index overhead.

## Dependencies
The file depends on UBIFS GC, commit, LEB return, writeback, LPT/lprops accounting, current credentials, capabilities, and math helpers for 64-bit divisions.

## Integration points
Write paths call budgeting before modifying in-memory/file data and release budgets after writes or cleanup. GC can trigger commits through the budget path. `statfs`-style reporting uses `ubifs_get_free_space()`.

## Risks
The calculations are intentionally pessimistic; underestimation risks unrecoverable no-space conditions during writeback or commit, while overestimation reduces usable capacity. `nospace` flags use barriers and must stay coherent with releases. Reserved-pool checks affect privilege semantics. Calling writeback from budgeting must avoid deadlocks with VFS locks.

## Test/build signals
Signals include UBIFS write-heavy tests near full capacity, reserved-pool behavior for root/group users, GC/commit pressure, statfs free-space expectations, dirty inode/page writeback, and assertions on nonnegative budgeting counters.

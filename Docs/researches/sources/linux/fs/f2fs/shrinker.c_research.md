# Research: sources/linux/fs/f2fs/shrinker.c

## Purpose

`shrinker.c` implements global F2FS memory-reclaim support. It registers mounted F2FS instances in a private list, reports reclaimable cache objects to the kernel shrinker, frees extent/NAT/free-NID caches during shrink scans, exposes a count of page-cache donation candidates, and provides a direct cache reclamation path for donated file ranges.

## Important APIs and Data Structures

- Global state: `f2fs_list` holds mounted `struct f2fs_sb_info` objects through `sbi->s_list`; `f2fs_list_lock` protects traversal and membership; `shrinker_run_no` tags scan rounds.
- Count helpers: `__count_nat_entries()` reads `NM_I(sbi)->nat_cnt[RECLAIMABLE_NAT]`, `__count_free_nids()` counts free NIDs above `MAX_FREE_NIDS`, and `__count_extent_cache()` sums zombie extent trees and extent nodes for a given extent type.
- Shrinker callbacks: `f2fs_shrink_count()` totals reclaimable read extent cache, block-age extent cache, clean NAT entries, and excess free NIDs across mounted instances; `f2fs_shrink_scan()` reclaims those caches up to `sc->nr_to_scan`.
- Donation APIs: `f2fs_donate_files()` totals `sbi->donate_files`; `f2fs_reclaim_caches()` reclaims donated inode page-cache ranges up to a requested KiB budget.
- Membership APIs: `f2fs_join_shrinker()` adds an instance to the global list; `f2fs_leave_shrinker()` drains extent caches for one instance and removes it from the list.
- Internal donation worker: `do_reclaim_caches()` rotates inodes from `inode_list[DONATE_INODE]`, grabs each inode safely with `igrab()`, invalidates the donation range, and marks `FI_DONATE_FINISHED`.

## Control Flow

`f2fs_join_shrinker()` adds a mounted filesystem to `f2fs_list` under the global spinlock. All global shrinker traversals start by taking this spinlock, then attempt `mutex_trylock(&sbi->umount_mutex)` before touching an instance. If the mutex is unavailable, the traversal skips that instance to avoid racing `f2fs_put_super()`.

`f2fs_shrink_count()` walks the global list and accumulates reclaimable entries from both extent cache types, clean NAT entries, and free NIDs above the configured reserve. It drops the global spinlock while holding an instance's `umount_mutex`, then reacquires the spinlock to advance. It returns `SHRINK_EMPTY` when nothing is reclaimable.

`f2fs_shrink_scan()` increments `shrinker_run_no`, walks the list, and skips instances already tagged with the current run number. For each locked instance it first shrinks age and read extent trees with `nr >> 2` budgets, then frees clean NAT entries and free NIDs with the remaining budget. After scanning an instance it moves that instance to the tail of `f2fs_list` for fairness and stops once the requested count has been freed.

`f2fs_reclaim_caches()` provides a separate reclaim path measured in KiB. It walks mounted instances while budget remains and calls `do_reclaim_caches()`. That helper converts KiB to pages, rotates through at most `sbi->donate_files` donated inodes, invalidates each unfinished donation range with `invalidate_inode_pages2_range()`, sets `FI_DONATE_FINISHED`, drops the inode, and returns the remaining KiB budget.

`f2fs_leave_shrinker()` drains both extent cache types for the leaving instance using exact current counts, then removes `sbi->s_list` under the global spinlock.

## Dependencies

- Internal headers: `f2fs.h` supplies `struct f2fs_sb_info`, extent tree fields, inode donation lists, flags, and locks; `node.h` supplies NAT/free-NID cache counters and reclaim helpers.
- External F2FS functions: `f2fs_shrink_age_extent_tree()`, `f2fs_shrink_read_extent_tree()`, `f2fs_try_to_free_nats()`, and `f2fs_try_to_free_nids()`.
- Kernel APIs: shrinker callback types, spinlocks, mutex trylock, linked lists, atomics, inode reference management (`igrab()`, `iput()`), inode locking, page-cache invalidation, and `cond_resched()`.

## Integration Points

- Mount/unmount code should call `f2fs_join_shrinker()` and `f2fs_leave_shrinker()` so each live superblock participates in global reclaim only while safe.
- Kernel memory pressure calls `f2fs_shrink_count()` and `f2fs_shrink_scan()` through the registered F2FS shrinker.
- Node-manager caches integrate through `NM_I(sbi)->nat_cnt`, `NM_I(sbi)->nid_cnt`, `f2fs_try_to_free_nats()`, and `f2fs_try_to_free_nids()`.
- Extent cache code integrates through per-type `sbi->extent_tree[]` counters and shrink functions for `EX_READ` and `EX_BLOCK_AGE`.
- Donation reclaim integrates with inode donation bookkeeping: `sbi->donate_files`, `sbi->inode_list[DONATE_INODE]`, `sbi->inode_lock[DONATE_INODE]`, `fi->donate_start`, `fi->donate_end`, and `FI_DONATE_FINISHED`.

## Risks

- Traversal relies on dropping and reacquiring `f2fs_list_lock` while holding an instance mutex. List movement and deletion must preserve `p = p->next` behavior and avoid stale list pointers.
- `shrinker_run_no` wraps intentionally skipping zero, but scan fairness depends on each visited `sbi->shrinker_run_no` being updated before list rotation.
- `nr >> 2` gives each extent cache a quarter of the requested scan budget. Small `nr_to_scan` values may reclaim no extent entries before NAT/free-NID reclaim.
- Donation invalidation runs under inode lock but after obtaining an inode reference from a list-protected `f2fs_inode_info`. Races with eviction or list removal rely on `igrab()` failure handling and inode donation list locking.
- `do_reclaim_caches()` returns remaining budget, not freed budget. Callers must preserve that convention or they may over-reclaim or under-reclaim.
- Skipping instances whose `umount_mutex` is busy avoids unmount races but can underreport reclaimable memory under concurrent unmount or long filesystem operations.

## Test and Build Signals

- Build should confirm shrinker callbacks match the kernel shrinker API used by this tree and that `struct f2fs_sb_info` contains `s_list`, `umount_mutex`, `shrinker_run_no`, extent trees, donation fields, and inode donation lists.
- Memory-pressure tests should verify that count and scan callbacks reclaim read extent, age extent, NAT, and free-NID caches without lockdep warnings.
- Fairness tests can mount multiple F2FS instances and confirm repeated scans rotate list entries and do not starve later mounts.
- Unmount-race tests should exercise shrink scans while unmounting and confirm `mutex_trylock()` skips unsafe instances without use-after-free.
- Donation tests should populate donated inode ranges, call `f2fs_reclaim_caches()`, verify page-cache invalidation and `FI_DONATE_FINISHED`, and confirm the returned KiB budget decreases according to reclaimed ranges.

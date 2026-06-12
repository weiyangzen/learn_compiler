# Research: sources/linux/fs/ubifs/shrinker.c

## Purpose
`shrinker.c` implements the UBIFS VM shrinker for Tree Node Cache memory. It frees clean cached znodes from mounted UBIFS instances when the kernel asks reclaimable filesystem memory to shrink. It also requests background commits when no clean znodes exist but dirty znodes could become reclaimable after commit.

## Important APIs and Data Structures
- Global `LIST_HEAD(ubifs_infos)` tracks mounted UBIFS instances.
- `DEFINE_SPINLOCK(ubifs_infos_lock)` protects the global instance list.
- `atomic_long_t ubifs_clean_zn_cnt` tracks globally clean reclaimable znodes.
- `ubifs_shrink_count()` reports reclaimable objects to the VM shrinker.
- `ubifs_shrink_scan()` performs reclaim in three age passes and can kick background commit.
- `shrink_tnc()` frees clean old enough subtrees inside one filesystem.
- `shrink_tnc_trees()` walks all mounted filesystems fairly, trying to lock each one.
- `kick_a_thread()` finds a filesystem with dirty znodes and requests background commit.

## Control Flow
`ubifs_shrink_count()` reads the global clean znode counter and returns it, except that a transient negative value is reported as one to keep the shrinker active.

`ubifs_shrink_scan()` first checks for clean znodes. If none exist, it calls `kick_a_thread()` so a background commit may convert dirty znodes to clean reclaimable ones. Otherwise it calls `shrink_tnc_trees()` with `OLD_ZNODE_AGE`, then `YOUNG_ZNODE_AGE`, then zero age until the scan target is met or no progress is possible.

`shrink_tnc_trees()` increments a run number, walks `ubifs_infos`, tries `c->umount_mutex` and `c->tnc_mutex`, calls `shrink_tnc()` while the filesystem cannot disappear and the TNC is stable, then moves the processed instance to the list tail for fairness.

`shrink_tnc()` traverses the TNC in level order. Clean znodes that are not on the commit `cnext` list and are old enough can have whole subtrees detached and destroyed with `ubifs_destroy_tnc_subtree()`. Per-filesystem and global clean counters are decremented by the number actually freed.

## Dependencies
The shrinker depends on TNC traversal/destruction helpers in `tnc_misc.c`, commit-state flags and counters maintained by `tnc.c` and `tnc_commit.c`, the global mounted-filesystem list manipulated in `super.c`, and the kernel shrinker API wired up by `super.c` module init.

It also depends on mutex/spinlock ordering: global list lock protects iteration, `umount_mutex` prevents teardown races, and `tnc_mutex` protects znode tree state.

## Integration Points
`super.c` allocates and registers the shrinker at module init, adds each mounted `ubifs_info` to `ubifs_infos` after mount succeeds, removes it on unmount/error cleanup, and checks the global list/counter on module exit. `tnc_misc.c` increments `ubifs_clean_zn_cnt` when loading clean znodes and decrements it when destroying the TNC. Commit end increments clean counters after dirty znodes become clean.

## Risks
- Counter updates are intentionally temporarily inconsistent and can be negative. Any new code assuming exact nonnegative counts would be wrong.
- The shrinker skips znodes on the `cnext` commit list because the list is not mutex-protected by design. Freeing those nodes would corrupt an in-flight commit.
- Lock ordering is delicate: the shrinker takes the global spinlock, tries `umount_mutex`, then tries `tnc_mutex`, and drops/reacquires the spinlock around real work.
- Returning `SHRINK_STOP` on contention is important. Spinning under unmount or TNC contention would harm reclaim behavior.
- Whole-subtree freeing relies on the invariant that if a subtree root is clean and old enough, children are also clean and no newer.

## Test and Build Signals
- Build coverage comes from UBIFS module compilation with the kernel shrinker API.
- Stress tests should mount multiple UBIFS volumes, populate and read enough data to load znodes, trigger memory pressure, and verify clean znode counters and unmount remain stable.
- Concurrency tests should combine reclaim with unmount, background commit, and TNC mutations.
- Commit/reclaim interaction tests should ensure znodes on `cnext` are skipped until commit end and become reclaimable afterward.

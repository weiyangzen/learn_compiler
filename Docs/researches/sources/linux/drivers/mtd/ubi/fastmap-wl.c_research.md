# Research: sources/linux/drivers/mtd/ubi/fastmap-wl.c

## Purpose
`fastmap-wl.c` integrates fastmap with UBI wear-leveling. It maintains fastmap user and wear-leveling PEB pools, reserves or returns anchor/data PEBs used to store fastmaps, schedules fastmap updates when pools are exhausted, and provides fastmap-aware PEB allocation to the rest of UBI.

## Important APIs and Data Structures
- `ubi->fm_pool` supplies PEBs for user-visible EBA allocation.
- `ubi->fm_wl_pool` supplies PEBs used internally by wear-leveling.
- `ubi->fm_anchor` is the reserved low-numbered anchor PEB needed for the fastmap superblock.
- `ubi_wl_get_fm_peb()` removes an anchor or normal fastmap PEB from the free wear-leveling tree.
- `ubi_refill_pools_and_lock()` refills pools and takes `fm_protect`, `work_sem`, and `fm_eba_sem` write locks for fastmap update.
- `ubi_wl_get_peb()` allocates a PEB from the fastmap user pool and returns with `fm_eba_sem` still held in read mode.
- `ubi_ensure_anchor_pebs()` schedules wear-leveling work when no anchor PEB is available.
- `ubi_wl_put_fm_peb()` returns fastmap-owned PEBs to the wear-leveling erase path.
- `ubi_is_erase_work()` identifies erase work items while fastmap is serialized.

## Control Flow
Fastmap updates can be triggered synchronously or through `update_fastmap_work_fn()`, which calls `ubi_update_fastmap()` and clears `fm_work_scheduled`. Pool refill first optionally waits for enough free PEBs by executing pending work, then takes fastmap/work/EBA locks, returns unused pool entries and old anchors to the free tree, chooses a new anchor if fastmap is enabled, and fills the user and WL pools from the wear-leveling free tree.

Allocation through `ubi_wl_get_peb()` takes `fm_eba_sem` for reading and checks pool exhaustion. If either pool is empty, it drops the read lock, writes a new fastmap, and retries. If the user pool is still empty it tries to synchronously produce free PEBs by running pending work, with a bounded retry count before returning `-ENOSPC`.

Wear-leveling allocation uses the WL pool. If the WL pool is exhausted in atomic contexts, the code schedules asynchronous fastmap work and returns `NULL`. `need_wear_leveling()` compares the highest available free erase counter with the lowest used erase counter to decide whether wear-leveling should run.

Anchor management first tries to find a suitable free PEB below `UBI_FM_MAX_START`; if none exists, it sets `fm_do_produce_anchor` and schedules a wear-leveling worker to produce one.

## Dependencies
This file depends on wear-leveling tree helpers and state (`wl_tree_add`, `wl_get_wle`, `find_wl_entry`, `find_mean_wl_entry`, `prot_queue_add`, `schedule_erase`, `wear_leveling_worker`, `do_work`), fastmap update APIs from `fastmap.c`, and synchronization fields in `struct ubi_device`.

## Integration Points
- `fastmap.c` calls `ubi_refill_pools_and_lock()`, `ubi_wl_get_fm_peb()`, `ubi_wl_put_fm_peb()`, `ubi_ensure_anchor_pebs()`, and `ubi_is_erase_work()` while writing or invalidating fastmaps.
- `eba.c` obtains new PEBs through `ubi_wl_get_peb()` and releases `fm_eba_sem` after mapping updates are safe.
- Wear-leveling code can use the local helper logic for internal PEB selection and fastmap work scheduling.
- `build.c` initializes pool sizes and fastmap flags at attach time.

## Risks
- `ubi_wl_get_peb()` intentionally returns while holding `fm_eba_sem` read-locked; callers must release it on every success/error path after completing EBA updates.
- Pool accounting must exclude fastmap storage PEBs and bad-block reservations correctly or UBI can over-allocate free PEBs.
- Anchor PEB availability is constrained to low PEB numbers; systems with few suitable low-numbered free PEBs may need wear-leveling work before fastmap can be written.
- Asynchronous fastmap update scheduling from atomic contexts can defer pool recovery; callers must handle `NULL` or `-ENOSPC`.
- The file relies on helpers defined elsewhere in the wear-leveling implementation, so isolated compilation of this file would not be meaningful.

## Test/Build Signals
- Fastmap-enabled builds should exercise pool refill, pool exhaustion, synchronous fastmap update, asynchronous work scheduling, and anchor production.
- Stress tests should run with background thread disabled or delayed to force `produce_free_peb()` paths.
- Media layouts with and without low-numbered free anchor PEBs should cover `ubi_ensure_anchor_pebs()`.
- Accounting checks should verify free counts before and after returning unused pool PEBs, writing fastmap, invalidating fastmap, and closing UBI.

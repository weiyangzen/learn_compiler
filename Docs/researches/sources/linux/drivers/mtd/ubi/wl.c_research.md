# Research: sources/linux/drivers/mtd/ubi/wl.c

## Purpose

`wl.c` implements UBI wear leveling, scrubbing, asynchronous erase work, bad-PEB retirement, and the per-device background thread. It manages physical eraseblocks in terms of erase counters and state trees, independent of higher-level volume policy except for volume/LEB labels carried on erase work.

## Important APIs And Data Structures

- Public entry points are `ubi_wl_init()`, `ubi_wl_close()`, `ubi_thread()`, `ubi_wl_get_peb()`, `ubi_wl_put_peb()`, `ubi_wl_scrub_peb()`, `ubi_wl_flush()`, `ubi_sync_erase()`, and `ubi_bitflip_check()`.
- `struct ubi_wl_entry` represents one PEB's erase counter and number, stored in RB trees or the protection queue.
- `ubi->free`, `ubi->used`, `ubi->scrub`, and `ubi->erroneous` classify PEBs. `ubi->pq[]` temporarily protects newly handed-out PEBs from immediate movement.
- `ubi->lookuptbl[pnum]` maps PEB number to WL entry.
- `struct ubi_work` represents pending erase or wear-leveling work on `ubi->works`, synchronized by `ubi->work_sem` and `ubi->wl_lock`.
- Fastmap hooks in `wl.h` can alter free-PEB selection and reserve anchor PEBs.

## Control Flow

Initialization builds WL state from attach lists. PEBs in `ai->erase` are scheduled for erasure, `ai->free` enters the free RB tree, volume PEBs enter used or scrub trees, and fastmap PEBs are either registered or erased. The function reserves one PEB for WL plus fastmap reserve needs, then schedules initial wear leveling if needed.

PEB allocation through `ubi_wl_get_peb()` obtains `fm_eba_sem`, ensures a free PEB exists or synchronously drains erase work, selects a mean/high-enough free entry, removes it from the free tree, adds it to the protection queue, verifies the usable region is all `0xFF`, and returns the PEB number with the fastmap/EBA read lock still held as documented.

PEB return through `ubi_wl_put_peb()` finds the WL entry, handles races with active move source/target, removes the entry from used/scrub/erroneous/protection state, and schedules erase work. Erase workers call `ubi_sync_erase()`, write a new EC header, return the entry to free state or fastmap anchor state, serve the protection queue, and schedule wear leveling.

Wear-leveling work picks a low-EC used or scrub source and a suitable free target. It reads the source VID header, calls `ubi_eba_copy_leb()` to move the LEB, handles race/copy/read/write/bitflip outcomes, returns source/target entries to appropriate trees, erases obsolete PEBs, or switches to read-only mode on unrecoverable errors. Scrubbing is a special wear-leveling move driven by bitflip detection.

The background thread waits for pending works, processes them via `do_work()`, honors freezer and thread-disable state, and switches the device read-only after too many consecutive failures.

## Dependencies

This file depends on Linux RB trees, lists, kthreads, freezer support, slabs, CRC via lower layers, UBI I/O erase/header routines, EBA copy operations, reserve accounting helpers, fastmap helper implementations when enabled, and debug self-check knobs.

## Integration Points

EBA obtains fresh PEBs from WL and returns obsolete PEBs to WL. `io.c` performs actual erase/write/read operations and bad-block marking. `vmt.c`, `upd.c`, and KAPI paths call `ubi_wl_flush()` to force pending erase work for metadata or synchronous semantics. Attach provides initial state through `struct ubi_attach_info`. Fastmap uses WL pools and anchor reservation to persist attach summaries.

## Risks

This file has dense concurrency: `wl_lock`, `work_sem`, `move_mutex`, `fm_eba_sem`, and `fm_protect` must be acquired in compatible order. Races with EBA remapping are handled through `move_from`, `move_to`, and `move_to_put`; mistakes can leak PEBs or erase live data. Error classification in `ubi_eba_copy_leb()` determines whether PEBs are protected, scrubbed, tortured, marked erroneous, erased, or force read-only mode. Bad-block reserve exhaustion can degrade availability. The protection queue advances by erase cycles, so workloads with disabled background thread may affect movement timing.

## Test/Build Signals

Test signals include attach initialization counts matching `good_peb_count`, successful get/put cycles, background erase completion, WL threshold-triggered movement, scrub scheduling after bitflips, bad-block retirement using reserved PEBs, flush for specific and wildcard volume/LEB pairs, background-thread failure transition to read-only mode, and fastmap-enabled/disabled builds. Lockdep and fault-injection tests are important for move/erase race paths.

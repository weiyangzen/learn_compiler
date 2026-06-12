# Research: sources/linux/drivers/md/md-llbitmap.c

## Purpose

`md-llbitmap.c` implements the lockless MD bitmap backend registered as bitmap submodule `ID_LLBITMAP`. It uses one byte of state per bitmap chunk, keeps all bitmap pages cached, and makes the write fast path mostly lockless through per-page reference barriers. It also adds lazy recovery behavior for RAID456 and sysfs controls for bitmap state inspection, daemon timing, barrier idle time, and proactive sync of unwritten RAID456 regions.

## Important APIs/Data Structures

- `enum llbitmap_state` defines byte states: unwritten, clean, dirty, need sync, syncing, need-sync unwritten, syncing unwritten, clean unwritten, and sentinel values.
- `enum llbitmap_action` defines state-machine actions from writes, sync start/end/abort, reload, daemon cleanup, discard, stale handling, proactive sync, clear-unwritten, and initialization.
- `state_machine[BitStateCount][BitmapActionCount]` encodes legal transitions.
- `struct llbitmap_page_ctl` controls one cached bitmap page: raw state pointer, page, expiry, flags, wait queue, `percpu_ref active`, and per-block dirty bits.
- `struct llbitmap` stores mddev, page controls, page and I/O geometry, chunk geometry, daemon/barrier timing, pending timer, daemon work, flags, events-cleared, and write-behind state.
- `llbitmap_ops` implements `struct bitmap_operations` for create/load/destroy, write/discard, unplug/flush, recovery skip/start/end, stats, sysfs groups, and write-behind.

## Control Flow

`llbitmap_create()` validates support constraints in `llbitmap_check_support()`: no MD journal, persistent metadata, no file bitmap, no external metadata, and no dm-raid. It allocates `struct llbitmap`, derives `io_size` and `blocks_per_page`, initializes timer/work/wait state, installs `mddev->bitmap`, and calls `llbitmap_read_sb()`.

`llbitmap_read_sb()` reads the bitmap superblock from underlying devices, validates magic/version/UUID/chunksize/daemon sleep, handles `BITMAP_FIRST_USE` by calling `llbitmap_init()`, and otherwise caches all pages with `llbitmap_cache_pages()`. Initialization chooses a chunksize that fits reserved space, may initialize RAID456 arrays as `BitCleanUnwritten` after zeroing all disks when write-zeroes-unmap is supported, writes initial states, and flushes the bitmap.

The write fast path is `llbitmap_start_write()` and `llbitmap_end_write()`. Start-write raises a per-page barrier with `percpu_ref_tryget_live()`, then applies `BitmapActionStartwrite` over the affected chunks. End-write releases the same page references. Dirty page/block tracking is done by `llbitmap_write()` and `llbitmap_set_page_dirty()`, including "infecting" all bits in a logical-block-sized bitmap subpage to amortize bitmap write overhead for repeated nearby writes.

Daemon cleanup is timer/work based. First dirty transitions arm `pending_timer`; `llbitmap_pending_timer_fn()` queues `md_llbitmap_daemon_fn()`. The daemon skips degraded arrays, suspends expired pages by killing their percpu ref, waits for active writers, transitions dirty bits to clean with `BitmapActionDaemon`, resumes pages, and re-arms the timer if dirty pages have not expired.

Unplug and flush write dirty bitmap blocks to all non-faulty rdevs. `llbitmap_unplug()` schedules `llbitmap_unplug_fn()` on a separate workqueue to avoid bio-list deadlock in submit context. `llbitmap_flush()` forces daemon cleanup, marks pages for flush, then writes every bitmap block with `__llbitmap_flush()`.

Recovery uses byte states instead of counters. `llbitmap_skip_sync_blocks()` skips unwritten, clean-unwritten, and selected clean/dirty regions depending on recovery flags and degraded status. `llbitmap_start_sync()` transitions one chunk to syncing state and handles recovery-specific cleanup of clean-unwritten regions. `llbitmap_end_sync()` aborts from the current offset to the end on sync interruption, while `llbitmap_close_sync()` marks sync completion and lets the daemon clear dirty states. `llbitmap_cond_end_sync()` periodically persists recovery progress and flushes bitmap state.

## Dependencies

The file depends on MD core helpers and flags from `md.h`, shared bitmap definitions from `md-bitmap.h`, block zeroout and block-device capability helpers, workqueues, timers, percpu refs, page I/O helpers, and MD recovery flags including `MD_RECOVERY_LAZY_RECOVER`, `MD_RECOVERY_SYNC`, `MD_RECOVERY_RECOVER`, and `MD_RECOVERY_REQUESTED`.

## Integration Points

- Registered through `md_llbitmap_init()` with workqueues `md_llbitmap_io` and `md_llbitmap_unplug`; unregistered by `md_llbitmap_exit()`.
- MD I/O calls `start_write`, `end_write`, `start_discard`, `end_discard`, `unplug`, and `flush`.
- MD recovery calls `blocks_synced`, `skip_sync_blocks`, `start_sync`, `end_sync`, `close_sync`, and `cond_end_sync`.
- The backend updates `mddev->recovery` and wakes `mddev->thread` when state transitions require sync or lazy RAID456 recovery.
- Sysfs group `llbitmap` exposes `bits`, `metadata`, `daemon_sleep`, `barrier_idle`, and write-only `proactive_sync`.
- Underlying devices receive bitmap writes through `md_write_metadata()` at bitmap offset plus each rdev superblock start.

## Risks

- The state machine is the correctness boundary; any missing transition can either skip needed recovery or cause unnecessary sync.
- `llbitmap_read_sb()` frees the temporary superblock page while still using the mapped pointer order at function exit, so changes around page lifetime/mapping require care.
- Per-page barriers rely on balanced start/end write and discard calls; missed releases can block daemon cleanup.
- Dirty-bit infection improves performance but deliberately dirties more bitmap states than the triggering write, increasing recovery work.
- RAID456 zero-all-disks initialization is destructive by design for first-use clean-unwritten optimization and must only run in the intended creation path.
- The backend lacks clustered slot callbacks, so it should not be used where `md-cluster.c` expects classic bitmap cluster operations.

## Test/Build Signals

- Requires `CONFIG_MD_LLBITMAP` for active init/exit registration.
- Build tests should cover block-device zeroout helpers, percpu-ref usage, sysfs attributes, and workqueue setup/cleanup.
- Runtime tests should cover first-use initialization, stale reload, normal and degraded writes, daemon expiry, discard transitions, lazy RAID456 recovery, clean-unwritten handling during recovery, proactive sync, unplug deadlock avoidance, flush, and write-behind waiters.

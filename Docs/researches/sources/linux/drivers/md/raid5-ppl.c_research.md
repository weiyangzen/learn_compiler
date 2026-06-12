# Research: sources/linux/drivers/md/raid5-ppl.c

## Purpose

`raid5-ppl.c` implements the RAID5 Partial Parity Log (PPL), a distributed log used to close the RAID5 write hole without using a separate journal device. The file logs enough partial parity metadata before RAID5 data/parity writes so that, after an unclean shutdown, parity can be reconstructed for affected stripes.

The implementation stores one PPL area per array member disk. A stripe write is logged to the PPL on the stripe's parity disk. Each log write contains a 4 KiB `struct ppl_header` plus partial parity pages for one or more logged entries. Full-stripe writes are represented as entries with no partial parity payload; recovery can recompute parity from data for those stripes.

The file also handles PPL initialization, member validation, log loading, dirty-array recovery, log-space clearing, per-disk cache flushes, quiesce behavior, disk add/remove updates, and a placeholder sysfs write-hint attribute.

## Important APIs and Data Structures

### Core private structures

- `struct ppl_conf`: top-level PPL state stored in `r5conf->log_private`.
  - Holds `mddev`, `child_logs`, disk count, logical `block_size`, array `signature`, global sequence counter, biosets, mempool/cache for `ppl_io_unit`, recovery counters, no-memory retry list, and `write_hint`.
- `struct ppl_log`: one child log per RAID disk.
  - Tracks the associated `md_rdev`, current pending `ppl_io_unit`, all units in `io_list`, next PPL sector, per-entry available space, multiple-PPL mode, write-cache state, and a disk flush bitmap.
- `struct ppl_io_unit`: one complete PPL write.
  - Owns a header page, entry count, total partial parity size, generation sequence, linked stripes, pending stripe/flush counters, submitted flag, and an inline `bio` with inline bvecs.

### Exported or externally integrated functions

- `ops_run_partial_parity(...)`: computes the partial parity page for a stripe using async_tx primitives.
- `ppl_init_log(struct r5conf *conf)`: allocates/configures PPL state, validates member PPL areas, loads/recover logs, and enables `MD_HAS_PPL`.
- `ppl_exit_log(struct r5conf *conf)`: tears down PPL state and clears PPL-related md flags.
- `ppl_write_stripe(struct r5conf *conf, struct stripe_head *sh)`: traps a stripe into the appropriate child PPL log before RAID data/parity writes.
- `ppl_write_stripe_run(struct r5conf *conf)`: submits the first unsubmitted io unit for each child log.
- `ppl_stripe_write_finished(struct stripe_head *sh)`: completes io-unit accounting after RAID data/parity writeback.
- `ppl_modify_log(struct r5conf *conf, struct md_rdev *rdev, bool add)`: updates a child log when a member is added or removed.
- `ppl_quiesce(struct r5conf *conf, int quiesce)`: waits for submitted io units to drain during quiesce.
- `ppl_handle_flush_request(struct bio *bio)`: handles flush-only bios directly and strips `REQ_PREFLUSH` from non-empty bios for retry.
- `ppl_write_hint`: sysfs entry whose store path validates PPL availability but does not persist or use the parsed value.

### Important on-disk/header structures

The file uses PPL metadata from included RAID/md headers:

- `struct ppl_header`: one 4 KiB PPL header containing signature, generation, checksum, entry count, reserved bytes, and entries.
- `struct ppl_header_entry`: describes logged data range, parity disk, data size, partial parity size, and partial parity checksum.
- `PPL_HEADER_SIZE`, `PPL_HDR_RESERVED`, and `PPL_HDR_MAX_ENTRIES`: header layout limits.

### Stripe fields used

The code relies heavily on `struct stripe_head` fields:

- `sh->sector`, `sh->pd_idx`, `sh->disks`, `sh->raid_conf`
- `sh->dev[i].flags`, `sh->dev[i].page`, `sh->dev[i].sector`
- `sh->ppl_page`, `sh->ppl_io`, `sh->log_list`, `sh->state`, `sh->count`
- reconstruct state values `reconstruct_state_prexor_drain_run` and `reconstruct_state_drain_run`

## Control Flow

### Partial parity computation

`ops_run_partial_parity()` prepares `sh->ppl_page` before the stripe is logged:

1. In read-modify-write mode (`reconstruct_state_prexor_drain_run`), the prior prexor operation has already accumulated old data/parity into the parity page, so the function copies the parity page into `ppl_page`.
2. In reconstruct-write mode (`reconstruct_state_drain_run`), the function XORs all up-to-date unchanged data pages into `ppl_page`.
3. Other reconstruct states leave the async transaction unchanged.

This creates the partial parity payload later checksummed and appended to PPL io units for non-full-stripe writes.

### Logging a stripe

`ppl_write_stripe()` is the entry point for trapping normal RAID5 writes:

1. It rejects stripes already attached to a PPL io unit, syncing stripes, stripes without a `ppl_page`, stripes whose parity disk is not being written, or parity disks that are not in sync.
2. It selects `child_logs[sh->pd_idx]`, because a write is logged on the parity disk for the stripe.
3. It verifies the child log has a non-faulty `rdev`, marks the stripe `STRIPE_LOG_TRAPPED`, clears `STRIPE_DELAYED`, increments the stripe reference, and calls `ppl_log_stripe()`.
4. If no io unit can be allocated, the stripe is placed on `ppl_conf->no_mem_stripes` for retry.

`ppl_log_stripe()` creates or reuses the current io unit. It determines the modified data disks from `R5_Wantwrite`, attempts to append the stripe to the last header entry when it is contiguous and modifies the same disks, or creates a new entry. It increments `data_size`, appends one `ppl_page` and updates CRC for partial writes, links the stripe to the io unit, increments `pending_stripes`, and stores `sh->ppl_io`.

### Submitting a PPL io unit

`ppl_write_stripe_run()` iterates all child logs and calls `ppl_submit_current_io()`.

`ppl_submit_current_io()` submits only the first non-submitted io unit on a child log. If that io unit is also `current_io`, the current pointer is cleared so subsequent trapped stripes allocate a new unit.

`ppl_submit_iounit()` finalizes the header and bio:

1. If the log device disappeared or is faulty, it completes through `ppl_log_endio()` without issuing media I/O.
2. It converts entry `data_sector` from 512-byte sectors to `ppl_conf->block_size` units, finalizes entry checksums, fills header entry count, and writes the header checksum.
3. In multiple-PPL mode, it wraps `next_io_sector` to the start of the PPL area if the next write would not fit.
4. It adds the header page to the bio, records any data disks requiring post-write cache flushes, and appends all non-full-stripe `ppl_page` payloads.
5. If the inline bio fills, it chains additional bios from `ppl_conf->bs`.
6. It submits the bio chain.

`ppl_log_endio()` runs when the PPL write completes. On error it calls `md_error()`. It releases each trapped stripe by removing it from the io-unit list, setting `STRIPE_HANDLE`, and calling `raid5_release_stripe()`, which allows normal RAID data/parity writeback to proceed.

### Completing logged writes and flushing caches

After RAID data/parity writes complete, `ppl_stripe_write_finished()` clears `sh->ppl_io` and decrements `io->pending_stripes`. When the last stripe finishes:

- If `io->log->disk_flush_bitmap` is nonzero, `ppl_do_flush()` submits `REQ_PREFLUSH` bios to affected non-faulty member devices whose write cache was detected as enabled.
- Otherwise `ppl_io_unit_finished()` removes the io unit, frees it, retries one no-memory stripe if present, and wakes `wait_for_quiescent`.

`ppl_flush_endio()` handles each flush completion, reports disk errors through `md_error()`, releases the flush bio, and frees the io unit after the last pending flush completes.

### Recovery

`ppl_load()` scans all child logs with present `rdev`s. Each child uses `ppl_load_distributed()`:

1. Read possible PPL headers from the member's PPL area.
2. Validate header CRC and signature. For external metadata, the first signature is accepted from userspace-managed metadata and later signatures must match across drives.
3. Track the latest valid header by generation and PPL offset.
4. If starting a dirty array (`!mddev->pers` and `resync_offset != MaxSector`), call `ppl_recover()`.
5. If starting the array and recovery did not fail, write an empty header with `ppl_write_empty_header()`.

`ppl_recover()` verifies each entry's partial parity checksum by reading the logged partial parity payload. Matching entries are passed to `ppl_recover_entry()`, while mismatches increment `mismatch_count` and are skipped. After entries are processed, it flushes the member device cache.

`ppl_recover_entry()` reconstructs parity for each affected block:

1. Compute the RAID data sector range and number of data disks from entry `data_size` and `pp_size`.
2. Choose a larger block size when a 512-byte external block size can be coalesced into full RAID stripe chunks.
3. For each block offset, read all required modified data disks if available and in sync.
4. XOR those data pages into an accumulator page.
5. If partial parity exists, read the logged PPL data and XOR it in.
6. Map the RAID sector to the parity disk with `raid5_compute_sector()`, verify it matches the entry parity disk and log device, and write the reconstructed parity.

After successful dirty-array startup recovery with no mismatches, `ppl_init_log()` may mark the array clean by setting `resync_offset = MaxSector` and `MD_SB_CHANGE_CLEAN`.

### Initialization and teardown

`ppl_init_log()` enforces constraints:

- Only 4 KiB `PAGE_SIZE` is supported.
- Only RAID level 5 is accepted.
- PPL is incompatible with bitmaps and journal mode.
- The disk count must fit in `ppl_log.disk_flush_bitmap`.

It allocates `ppl_conf`, the io-unit cache/mempool, biosets, and child logs. It initializes the array signature and block size differently for native vs external metadata, validates each member PPL area, initializes child logs, loads/recover existing logs, and sets `MD_HAS_PPL`.

`ppl_exit_log()` and `__ppl_exit_log()` clear `MD_HAS_PPL`/`MD_HAS_MULTIPLE_PPLS`, free child logs, destroy biosets, drain the mempool/cache, and free `ppl_conf`.

## Dependencies

Visible direct includes:

- Linux kernel APIs: `kernel.h`, `blkdev.h`, `slab.h`, `crc32c.h`, `async_tx.h`, `raid/md_p.h`
- Local md/raid headers: `md.h`, `raid5.h`, `raid5-log.h`

Major API families used:

- Block I/O: `bio_init()`, `bio_alloc_bioset()`, `bio_add_page()`, `__bio_add_page()`, `bio_chain()`, `submit_bio()`, `bio_put()`, `bio_endio()`, `blkdev_issue_flush()`, `blkdev_issue_zeroout()`, `sync_page_io()`
- Memory/lifetime: `kmem_cache`, `mempool`, `bioset`, `alloc_page()`, `__free_page()`
- RAID/md: `md_error()`, `md_find_rdev_rcu()`, `md_wakeup_thread()`, `raid5_release_stripe()`, `raid5_compute_sector()`, md flags and stripe state flags
- Async parity operations: `async_memcpy()`, `async_xor()`, `async_tx_quiesce()`, `init_async_submit()`
- Synchronization: mutexes, spinlocks, atomics, RCU read-side locking, wait queues, IRQ save/restore
- Integrity: CRC32C checksums for both PPL headers and partial parity entries

## Integration Points

- `r5conf->log_private` owns `struct ppl_conf` for the RAID5 personality when PPL is enabled.
- `struct stripe_head` is extended by this subsystem through `sh->ppl_page`, `sh->ppl_io`, and `sh->log_list`.
- Runtime write flow integrates with RAID5 log hooks through exported `ppl_*` functions.
- PPL recovery integrates with array startup before the RAID personality is fully active, using `mddev->pers` and `mddev->resync_offset` to decide whether recovery is needed.
- Member add/remove paths call `ppl_modify_log()` to validate a replacement device, write an empty header, and update the child log's `rdev`.
- Flush handling integrates with incoming bio flush semantics through `ppl_handle_flush_request()` and with writeback-cache ordering through `ppl_do_flush()`.
- Sysfs exposes `ppl_write_hint`, but this implementation only validates the request and returns success for valid input; `ppl_write_hint_show()` always reports `0`.

## Risks

- Correctness depends on strict write ordering: the PPL write must reach stable storage before trapped stripes are released for data/parity writes, and affected write-cache devices must be flushed before the io unit is retired.
- Recovery skips entries with partial parity checksum mismatch. This avoids applying corrupt PPL data but can leave parity unrecovered for those entries and increments `mismatch_count`.
- Header selection in multiple-PPL mode relies on valid CRCs, signature matching, and monotonically useful generation values. Corrupted headers stop scanning at the previous valid header.
- Disk layout validation is critical. `ppl_validate_rdev()` prevents PPL overlap with data and superblock regions and shrinks the configured PPL size to a stripe-aligned usable size.
- `BUG_ON()` checks in recovery assume the entry parity disk maps to the log device. If metadata is inconsistent enough to violate this, recovery can panic rather than degrade gracefully.
- The implementation assumes 4 KiB pages and rejects other `PAGE_SIZE` values.
- `ppl_log_stripe()` uses `BUG_ON(!data_disks)`, so callers must only send stripes with actual data writes.
- The retry path for no-memory stripes only releases one queued stripe when each io unit finishes, so allocation pressure can throttle progress.
- The `disk_flush_bitmap` is stored per child log and reused across submission/completion phases; the warning before filling it expects no stale flush bits.
- `ppl_write_hint_store()` parses a value but does not store it, so the sysfs attribute appears intentionally inert or incomplete in this source.

## Test and Build Signals

- In-file initialization checks provide build/runtime guardrails: RAID level must be 5, `PAGE_SIZE` must be 4096, bitmaps and journal mode are rejected, and disk count must fit the flush bitmap.
- The file contains many `pr_debug()` trace points for logging, submission, recovery, checksum mismatch, and I/O error paths.
- Error paths are explicit and usually propagate `-ENOMEM`, `-EIO`, `-EINVAL`, `-ENODEV`, `-ENOSPC`, or `-EAGAIN`.
- Media I/O failures call `md_error()` on the affected member, which is the visible failure signal to md error handling.
- Recovery success/failure is reflected in `ppl_conf->recovered_entries` and `ppl_conf->mismatch_count`; startup logic uses those counters to decide whether the array can be marked clean.
- There are no self-tests or standalone test harnesses in this source file. Practical validation would need kernel build coverage plus md RAID5 PPL runtime tests covering normal logged writes, full-stripe writes, write-cache flush ordering, dirty-array recovery, corrupted header/entry checksums, missing/faulty members, disk replacement via `ppl_modify_log()`, and quiesce behavior.

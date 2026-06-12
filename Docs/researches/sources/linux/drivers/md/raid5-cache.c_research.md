# Research: sources/linux/drivers/md/raid5-cache.c

## Purpose
This file implements the RAID5/RAID6 write journal and write-back cache used by the MD RAID5 personality. It logs stripe data and parity to a dedicated journal device, recovers logged writes after crashes, manages journal-space reclaim, exposes journal mode control, and supports write-back caching of data-only stripes.

## Important APIs/Data Structures
- Public functions exported through `raid5-log.h` include `r5l_init_log`, `r5l_exit_log`, `r5l_start`, `r5l_write_stripe`, `r5l_write_stripe_run`, `r5l_flush_stripe_to_raid`, `r5l_stripe_write_finished`, `r5l_handle_flush_request`, `r5l_quiesce`, `r5l_log_disk_error`, `r5c_is_writeback`, `r5c_try_caching_write`, `r5c_cache_data`, `r5c_finish_stripe_write_out`, `r5c_flush_cache`, `r5c_check_stripe_cache_usage`, `r5c_check_cached_full_stripe`, `r5c_update_on_rdev_error`, and `r5c_big_stripe_cached`.
- `struct r5l_log` is the journal state: journal rdev, UUID checksum seed, circular log head/tail, sequence numbers, current `r5l_io_unit`, ordered io-unit lists, no-space/no-memory stripe queues, mempools, reclaim thread, flush bio, journal mode, cached-stripe list, and radix tree for cached big stripes.
- `struct r5l_io_unit` represents one metadata block plus following payload pages in the circular log. It tracks meta page offset, current/split bio, pending stripe count, sequence, log range, stripe list, flush/FUA flags, deferred submission state, and flush barrier bios.
- `struct r5l_recovery_ctx` tracks crash recovery scanning, read-ahead pages, cached stripes, current position and sequence, and counts of data-only versus data-parity recovered stripes.
- The file uses on-disk `r5l_meta_block`, `r5l_payload_data_parity`, and `r5l_payload_flush` formats from MD RAID metadata headers.

## Control Flow
- Initialization through `r5l_init_log` validates 4 KiB pages and metadata capacity, allocates `r5l_log`, mempools, bioset, reclaim thread, work items, and marks the MD device with `MD_HAS_JOURNAL`. `r5l_start` then calls `r5l_load_log` to validate or create the log checkpoint and replay existing log contents.
- Stripe logging starts in `r5l_write_stripe` for write-through or write-out phases. It calculates page checksums, reserves circular log space, appends metadata and data/parity pages to the current io unit, queues the stripe on that unit, and wakes reclaim when space is tight.
- Write-back caching starts in `r5c_try_caching_write`, which places clean overwrite stripes into caching phase, marks pages for draining, counts the containing big stripe in a radix tree, and sets `STRIPE_LOG_TRAPPED`. `r5c_cache_data` later writes data-only payloads to the journal.
- `r5l_write_stripe_run` submits the current io unit. Completion through `r5l_log_endio` advances io-unit state, runs logged stripes in order, handles null flush and flush payload completions, and wakes RAID5 or reclaim as needed.
- If the journal device has volatile write cache, `r5l_flush_stripe_to_raid` performs an ordered flush before logged stripes are allowed to write to RAID disks.
- Reclaim runs in `r5l_reclaim_thread`, first pushing cached stripes out of write-back cache via `r5c_do_reclaim`, then advancing `last_checkpoint` through `r5l_do_reclaim`, writing the superblock tail and discarding reclaimed log space when possible.
- Recovery scans metadata blocks from `last_checkpoint`, verifies metadata and payload CRCs, replays data-parity stripes directly to RAID disks, loads data-only stripes into cache, rewrites data-only stripes to a safe new journal region, updates log head/tail/sequence, and then flushes cached data-only stripes through the normal state machine.
- Journal mode is shown and changed through `r5c_journal_mode`; `r5c_journal_mode_set` rejects write-back mode when the array is degraded.

## Dependencies
- Includes `md.h`, `raid5.h`, `md-bitmap.h`, and `raid5-log.h`.
- Depends on block-layer bio APIs, flush/FUA flags, discard, journal rdev data offsets, and synchronous page I/O.
- Uses CRC32C for metadata and data checksums, random sequence initialization, kernel threads, workqueues, mutexes, spinlocks, atomics, wait queues, mempools, biosets, radix trees, and stripe-cache APIs from RAID5.
- Uses RAID5 state bits and helpers such as `STRIPE_R5C_CACHING`, `STRIPE_LOG_TRAPPED`, `R5_Wantwrite`, `R5_InJournal`, `raid5_compute_sector`, `raid5_compute_blocknr`, `raid5_get_active_stripe`, `raid5_release_stripe`, `raid5_set_cache_size`, and `raid5_calc_degraded`.

## Integration Points
- `raid5-log.h` dispatches RAID5 personality calls to this file when `conf->log` is present.
- The RAID5 stripe state machine calls cache helpers to decide whether writes can be cached, to log stripes, to run pending log I/O, to mark stripe writeout completion, and to check whether chunk-aligned reads must avoid stale cached data.
- MD sysfs exposes `journal_mode`, allowing `write-through` and `write-back` mode selection.
- MD error handling calls `r5c_update_on_rdev_error`; write-back cache is disabled asynchronously when the array becomes degraded or the journal device fails.
- MD lifecycle code calls `r5l_init_log`, `r5l_start`, `r5l_quiesce`, and `r5l_exit_log` as the array starts, stops, and reconfigures.

## Risks
- The circular log requires strict ordering between metadata writes, payload writes, cache flushes, RAID disk writes, checkpoint updates, and discard. Ordering bugs can make crash recovery miss or replay stale data.
- Write-back mode keeps user data only in the journal until reclaim; degraded-mode transitions and journal-device errors must disable writeback without losing trapped stripes.
- Reclaim and normal RAID5 processing can wait on each other. The code has explicit deadlock avoidance around superblock updates and quiesce, including a `mddev_trylock` path that may skip discard.
- The recovery scanner must tolerate corrupt or partial metadata, checksum mismatches, sequence gaps, wraparound, and memory pressure while still leaving the journal in a safe state.
- Big-stripe radix-tree accounting is encoded through shifted pointer values and stripe state bits. Counter mismatches can incorrectly allow chunk-aligned reads while newer data is only in cache.
- Metadata capacity is limited by one 4 KiB page; very large arrays are rejected, and any future format growth must preserve this bound.

## Test/Build Signals
- Build signals include successful compilation with `PAGE_SIZE == 4096` assumptions, RAID5 metadata structures, and the exported `r5c_journal_mode_set` symbol.
- Runtime tests should cover write-through logging, write-back cached overwrites, flush and FUA requests, volatile journal cache flush ordering, log wraparound, no-space and no-memory queues, and reclaim thresholds.
- Recovery tests should simulate clean shutdown, partial metadata, bad metadata CRC, bad payload CRC, data-only stripes, data-parity stripes, log wraparound, memory pressure, and repeated crashes during rewrite of data-only stripes.
- Integration tests should verify degraded arrays reject write-back, write-back is disabled on rdev or journal errors, chunk-aligned reads are blocked for cached big stripes, and sysfs `journal_mode` transitions are serialized with suspend/lock.

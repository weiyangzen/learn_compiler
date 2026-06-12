# Research: sources/linux/drivers/md/raid5.c

## Purpose

`raid5.c` implements the Linux MD RAID4, RAID5, and RAID6 personality driver. It maps logical bios onto parity-protected stripe geometry, manages an in-memory stripe cache, drives reads/writes/discards, handles degraded reconstruction, parity check/repair, recovery, replacement, reshape, and integrates optional RAID5 journal/PPL consistency support.

The file is centered on `struct r5conf` as the array-private controller state and `struct stripe_head` as the active unit of work. A stripe collects per-device `struct r5dev` state, pending read/write bios, parity indexes, generation information for reshape, and operation flags. The driver turns each stripe into asynchronous copy/XOR/PQ operations plus physical bios to member devices.

## Important APIs and Data Structures

- MD personality callbacks are exported through three `struct md_personality` instances: `raid4_personality`, `raid5_personality`, and `raid6_personality`. They share most callbacks, including `raid5_make_request`, `raid5_run`, `raid5_free`, `raid5_status`, `raid5_error`, `raid5_add_disk`, `raid5_remove_disk`, `raid5_spare_active`, `raid5_sync_request`, `raid5_resize`, `raid5_size`, `raid5_quiesce`, reshape hooks, takeover hooks, and consistency-policy hooks.
- `raid5_make_request()` is the block-layer request entry point. It handles flushes, optimized aligned reads, discard, reshape coordination, request context allocation, stripe mapping, batching, and final bio completion.
- `raid5_compute_sector()` maps logical sectors to member-device stripe sectors plus data/parity indexes. `raid5_compute_blocknr()` performs the inverse mapping for a given stripe/device slot. These functions encode RAID4, RAID5, and RAID6 layout algorithms.
- `raid5_get_active_stripe()`, `raid5_release_stripe()`, `init_stripe()`, `grow_stripes()`, `shrink_stripes()`, and related helpers implement stripe cache allocation, hashing, reference counting, inactive lists, resize, and shrinker behavior.
- `handle_stripe()` is the core stripe state machine. It analyzes per-device state, services reads, schedules write/parity work, handles degraded or failed cases, coordinates check/repair, replacement, expansion, journal writeback, and finally submits async operations and member-device IO.
- `struct stripe_head_state` is a transient analysis result used inside `handle_stripe()` to count locked, uptodate, read, write, failed, syncing, replacing, expanding, and journal states before deciding what to do next.
- `struct stripe_request_ctx` tracks a single upper-layer bio across one or more stripes. It stores the first/last sectors, a bitmap of stripe sectors still needing attachment, a preflush marker, and the last stripe used for full-stripe batching.
- Async operation helpers such as `ops_run_biofill()`, `ops_run_compute5()`, `ops_run_compute6_1()`, `ops_run_compute6_2()`, `ops_run_prexor5()`, `ops_run_prexor6()`, `ops_run_biodrain()`, `ops_run_reconstruct5()`, `ops_run_reconstruct6()`, `ops_run_check_p()`, and `ops_run_check_pq()` bridge stripe state to `async_tx`, XOR, and RAID6 syndrome operations.
- Worker infrastructure uses `raid5d()` as the MD thread and optional per-NUMA worker groups through `raid5_wq`, `raid5_do_work()`, `raid5_wakeup_stripe_thread()`, `alloc_thread_groups()`, and `free_thread_groups()`.
- Sysfs controls include `stripe_cache_size`, `stripe_cache_active`, `preread_bypass_threshold`, `group_thread_cnt`, `skip_copy`, `rmw_level`, `stripe_size`, journal mode, and PPL write hint.

## Control Flow

Normal IO starts in `raid5_make_request()`. Flushes are first offered to the journal path, with fallback to MD flush handling. Non-degraded, non-reshape reads may bypass the stripe engine through `chunk_aligned_read()` and `raid5_read_one_chunk()` when they fit safely in one chunk. Discards are routed to `make_discard_request()` and converted into whole-stripe discard/write work only when reshape is not active and discard is considered safe by queue limits.

For ordinary bios, `raid5_make_request()` allocates `stripe_request_ctx`, chooses a stripe start sector, and repeatedly calls `make_stripe_request()`. That function classifies the request relative to reshape progress, maps logical sectors through current or previous geometry, acquires a stripe with `raid5_get_active_stripe()`, attaches the bio to all covered data devices via `add_all_stripe_bios()`, optionally batches full-stripe writes, sets `STRIPE_HANDLE`, and releases the stripe through the plug/unplug path.

Handled stripes are drained by `raid5d()` or worker callbacks. `raid5d()` releases completed stripes, flushes bitmap batches, activates delayed preread stripes, retries failed aligned reads, selects priority stripes with `__get_priority_stripe()`, and calls `handle_active_stripes()`. Worker mode uses the same core path through `raid5_do_work()`.

`handle_stripe()` first prevents concurrent handling with `STRIPE_ACTIVE`, resolves batch errors, converts sync requests to active sync state, and calls `analyse_stripe()`. It may fail pending bios if the array exceeds tolerated degradation, run biofill for reads, finish completed reconstruct operations, return completed writes, handle cached journal data, schedule reads/computes for missing or needed blocks, process new writes through either direct dirtying or r5c writeback caching, run parity check/repair, write replacement devices, complete sync/replacement, repair read errors, perform expansion, and then submit `raid_run_ops()` plus `ops_run_io()`.

Write control flow splits between reconstruct-write and read-modify-write. `handle_stripe_dirtying()` decides whether enough data is available, whether prereads are needed, and whether to schedule reconstruction. `schedule_reconstruction()` marks data/parity pages locked, requests `STRIPE_OP_BIODRAIN`, `STRIPE_OP_PREXOR`, `STRIPE_OP_RECONSTRUCT`, and optional partial parity logging. `raid_run_ops()` executes requested async operations in dependency order; completions return to `handle_stripe()` by setting state and releasing the stripe.

Recovery and reshape use the same stripe engine. `raid5_sync_request()` handles resync/check/recovery stripes or delegates to `reshape_request()` while `MD_RECOVERY_RESHAPE` is active. `reshape_request()` marks destination stripes expanding, maps and reads source stripes using previous geometry, copies data in `handle_stripe_expansion()`, updates reshape progress/safe positions, and checkpoints metadata. `raid5_start_reshape()`, `end_reshape()`, and `raid5_finish_reshape()` update geometry, generation, metadata, and device sync state.

## Dependencies

This file depends on Linux block, bio, workqueue, kthread, sysfs, shrinker, CPU hotplug, memory allocation, seqcount, waitqueue, spinlock, and async transaction APIs. It includes RAID-specific headers `md.h`, `raid5.h`, `raid0.h`, `md-bitmap.h`, and `raid5-log.h`.

Internal dependencies visible from this file include MD core functions for thread registration, recovery, bitmap operations, array metadata, device bad-block tracking, queue limit stacking, and sysfs notification. It also relies on RAID5 log/cache helpers such as `log_init()`, `log_exit()`, `log_stripe()`, `log_write_stripe_run()`, `r5l_start()`, `r5l_flush_stripe_to_raid()`, `r5c_try_caching_write()`, `r5c_flush_cache()`, and PPL/partial parity helpers.

Parity and reconstruction depend on `async_tx` primitives and RAID6 syndrome operations: XOR, XOR validation, syndrome generation, syndrome validation, one-data RAID6 recovery, and two-data RAID6 recovery. The file also uses `raid6_call.xor_syndrome` availability to select or validate read-modify-write support for RAID6.

## Integration Points

- MD core registers the RAID4/5/6 personalities during `raid5_init()` and unregisters them in `raid5_exit()`.
- Block IO enters through each personality's `.make_request = raid5_make_request`; member-device bios are submitted through `submit_bio_noacct()`.
- Recovery enters through `.sync_request = raid5_sync_request`, with reshape through `.check_reshape`, `.start_reshape`, and `.finish_reshape`.
- Device management enters through `.hot_add_disk`, `.hot_remove_disk`, `.spare_active`, and `.error_handler`.
- Array lifecycle enters through `.run`, `.start`, `.free`, `.quiesce`, `.resize`, `.size`, `.status`, and `.prepare_suspend`.
- Consistency-policy changes enter through `.change_consistency_policy`, supporting transitions involving PPL and resync/journal state.
- Sysfs exposes runtime tuning for stripe cache size, active stripe count, preread bypass, worker thread count, skip-copy, RMW policy, stripe size, journal mode, and PPL write hints.
- CPU hotplug integration allocates and frees per-CPU scratch buffers used by async parity operations.
- The module parameter `devices_handle_discard_safely` gates whether discard can be advertised to upper layers after queue-limit analysis.

## Risks

- The stripe state machine is highly concurrent. Correctness depends on careful coordination among `device_lock`, hash locks, per-stripe locks, batch locks, waitqueues, atomic reference counts, and state bits.
- Reshape is especially sensitive because current and previous geometry coexist. `gen_lock`, `reshape_progress`, `reshape_safe`, `use_new_offset()`, and generation-tagged stripes must stay consistent to avoid mapping IO to the wrong member offset.
- Degraded writes combine several hard cases: read errors, bad-block logs, replacement devices, journal cache state, full-stripe batching, and RAID6 two-disk reconstruction. Small state-bit regressions can silently corrupt parity or data.
- Full-stripe batch handling improves throughput but adds aliasing risk. Batched stripes share head state and must be broken apart on errors or when state no longer permits batching.
- Discard is intentionally conservative. Advertising discard without devices that reliably return zeroes could produce inconsistent parity and data loss after later failures.
- Journal/PPL interactions restrict reshape, resize, and consistency-policy changes. The code rejects several combinations, so changes here can easily break startup or policy transitions.
- Memory pressure paths are nontrivial: stripe allocation, shrinker callbacks, per-CPU scratch buffers, mempools, pending bio deferral, and workqueue/MD-thread wakeups all interact with forward progress.

## Test and Build Signals

- Successful compilation requires RAID MD core headers, RAID5 header definitions, RAID0 takeover definitions, MD bitmap support, RAID5 log/PPL declarations, async_tx support, and RAID6 parity helpers.
- Module load should allocate `raid5wq`, set up CPU hotplug state `CPUHP_MD_RAID5_PREPARE`, and register RAID6, RAID5, then RAID4 personalities. Error paths must unwind registrations and the workqueue in reverse order.
- Startup tests should cover valid and invalid layout/chunk/device combinations in `raid5_run()` and `setup_conf()`, including RAID6 minimum devices, invalid chunk sizes, dirty degraded arrays, journal plus bitmap rejection, journal plus PPL rejection, and missing journal forcing readonly.
- IO tests should cover reads, writes, preflush, discard disabled/enabled by `devices_handle_discard_safely`, aligned-read fast path, retry of aligned-read failures, full-stripe write batching, partial writes, degraded reads, degraded writes, read-error correction, and replacement writes.
- Recovery tests should cover resync, check-only mismatch accounting, repair, bad-block handling, spare activation, replacement completion, and failure beyond `max_degraded`.
- Reshape tests should cover growing and shrinking disk count, chunk/layout changes, backwards reshape, in-place reshape restrictions, reshape interruption, IO waiting around reshape progress, and completion metadata updates.
- Runtime tuning tests should exercise sysfs changes for stripe cache size, worker group count, preread bypass threshold, skip-copy, RMW level, and stripe size where configurable.

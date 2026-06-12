# Research: sources/linux/block/blk-core.c

## Purpose
`blk-core.c` is the central block-layer submission path. It owns request-queue lifetime helpers, queue entry/exit gating, bio validation and remapping, the main `submit_bio*()` pipeline, polling support, I/O accounting hooks, and per-task plug flushing. In practice this file is the generic front door between filesystem or stacking-driver bios and either blk-mq or a disk-specific `submit_bio` callback.

## Important APIs And Data Structures
- `struct request_queue`: carries queue flags, limits, usage counters, timeout work, and driver hooks used across the file.
- `struct bio`: the submitted I/O object validated, possibly remapped, throttled, encrypted, and finally dispatched.
- `struct blk_plug`: per-task batching state used by `blk_start_plug()`, `__blk_flush_plug()`, and `blk_finish_plug()`.
- Queue lifetime APIs: `blk_alloc_queue()`, `blk_get_queue()`, `blk_put_queue()`, `blk_queue_enter()`, `blk_queue_exit()`, `blk_queue_start_drain()`, `blk_sync_queue()`.
- Submission APIs: `submit_bio()`, `submit_bio_noacct()`, `submit_bio_noacct_nocheck()`, `bio_poll()`.
- Validation helpers: `bio_check_ro()`, `bio_check_eod()`, `blk_partition_remap()`, `blk_check_zone_append()`, `blk_validate_atomic_write_op_size()`.
- Accounting / scheduling helpers: `bio_start_io_acct()`, `update_io_ticks()`, `blk_lld_busy()`, `kblockd_schedule_work()`, `blk_io_schedule()`.

## Control Flow
`submit_bio()` is the top-level entry. It updates read/write VM statistics, assigns I/O priority with `bio_set_ioprio()`, then delegates to `submit_bio_noacct()`.

`submit_bio_noacct()` is the real policy gate. It checks NOWAIT support, inline-encryption capability, fault-injection, read-only writes, end-of-device bounds, partition remapping, flush semantics, zoned append constraints, discard / secure erase / zeroes support, and atomic write sizing. If throttling via `blk_throtl_bio()` consumes the bio, submission stops there; otherwise it falls into `submit_bio_noacct_nocheck()`.

`submit_bio_noacct_nocheck()` starts blk-cgroup tracking, emits queue tracepoints, and serializes recursive `->submit_bio()` chains through `current->bio_list`. Bios for blk-mq-only queues take the simpler `__submit_bio_noacct_mq()` loop. Queues with custom `BD_HAS_SUBMIT_BIO` handlers use `__submit_bio_noacct()`, which sorts newly generated bios by same-level vs lower-level queue to keep stacked dispatch depth under control.

`__submit_bio()` wraps actual submission in a plug. It either hands the bio to `blk_mq_submit_bio()` or enters the queue and calls `disk->fops->submit_bio()`, while handling unsupported polled I/O.

Outside the submission path, queue lifetime is reference-counted with `blk_get_queue()` / `blk_put_queue()` and gated with `blk_queue_enter()` / `blk_queue_exit()`. Plugging APIs batch bios until size/count limits, task sleep, or explicit `blk_finish_plug()` force flush.

## Dependencies
- Core kernel subsystems: workqueues, timers, percpu refs, RCU, debugfs, PM runtime, VM accounting, tracepoints.
- Block internals: `blk-mq-sched.h`, `blk-cgroup.h`, `blk-throttle.h`, `blk-ioprio.h`, `blk-pm.h`.
- Optional features: inline encryption (`linux/blk-crypto.h`), integrity, zoned block devices, fault injection.

## Integration Points
- Filesystems and stacking drivers call `submit_bio()` or `submit_bio_noacct()`.
- Low-level drivers integrate through `blk_mq_submit_bio()` or `disk->fops->submit_bio()` / `poll_bio`.
- Block cgroup throttling, tracepoints, and I/O accounting all hook directly into this path.
- `blk-flush.c` depends on flush bios being normalized here before they become synthetic flush requests.
- Inline encryption setup from `blk-crypto.c` is enforced before dispatch.

## Risks
- The recursive bio-list handling is subtle; incorrect same-level/lower-level ordering would break stacked-driver behavior or blow stack depth.
- Queue enter/exit reference balancing is critical; mismatches can deadlock freeze/drain paths or use freed queues.
- Validation is fragmented across many operation types, so new opcodes can regress if they skip bounds or capability checks.
- Plug flushing affects both performance and deadlock avoidance; changes here can create reclaim stalls.

## Test/Build Signals
- Build signals: conditional code for `CONFIG_FAIL_MAKE_REQUEST`, polling, zoned devices, and inline encryption means this file is sensitive to many config matrices.
- Runtime signals: tracepoints such as `block_bio_queue`, `block_bio_remap`, `block_split`, and warnings for out-of-bounds or read-only writes provide direct observability.
- Good regression targets are bio submission tests covering flushes, zone append, polling, partition remap, queue freeze/drain, and stacked driver recursion.

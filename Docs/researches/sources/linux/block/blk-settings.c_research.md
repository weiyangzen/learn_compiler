# Research: sources/linux/block/blk-settings.c

## Purpose
Implements queue-limit initialization, validation, stacking, and commit logic for block devices. This is the central place where queue geometry, discard/write-zeroes/zoned limits, integrity constraints, atomic-write constraints, and queue depth updates are normalized before being exposed to the rest of the block layer.

## Important APIs/data structures
Major entry points are `blk_queue_rq_timeout()`, `blk_set_stacking_limits()`, `blk_apply_bdi_limits()`, `blk_validate_limits()`, `blk_set_default_limits()`, `queue_limits_commit_update()`, `queue_limits_commit_update_frozen()`, `queue_limits_set()`, `blk_stack_limits()`, `queue_limits_stack_bdev()`, `queue_limits_stack_integrity()`, `blk_set_queue_depth()`, `bdev_alignment_offset()`, and `bdev_discard_alignment()`. The dominant data structure is `struct queue_limits`, with substructure `struct blk_integrity`.

## Control flow
The file starts by building or resetting `queue_limits` defaults, then validates specialized limit classes: zoned-device constraints, integrity metadata geometry, and atomic-write boundaries and unit sizes. `queue_limits_commit_update()` is the atomic commit point: it assumes the caller holds `q->limits_lock`, reruns validation, rejects unsupported integrity-plus-inline-encryption combinations, copies the new limits into `q->limits`, and updates BDI read-ahead/io-page settings. `queue_limits_commit_update_frozen()` wraps that commit with a queue freeze/unfreeze. For stacked devices, `blk_stack_limits()` incrementally merges child-device limits into a top-level limits structure, reconciling feature inheritance, alignment, chunk geometry, discard geometry, and atomic-write compatibility while marking misalignment on failure cases. `blk_set_queue_depth()` is intentionally simple: update `q->queue_depth` and notify rq-qos policies.

## Dependencies
Depends on core block headers plus integrity, DMA, CRC, GCD/LCM helpers, backing-dev infrastructure, and internal `blk-rq-qos.h` / `blk-wbt.h`. Validation branches are controlled by configs such as `CONFIG_BLK_DEV_ZONED`, `CONFIG_BLK_DEV_INTEGRITY`, and `CONFIG_BLK_INLINE_ENCRYPTION`.

## Integration points
Submission and splitting paths in blk-mq read the limits finalized here. Sysfs writes in `blk-sysfs.c` begin with `queue_limits_start_update()` and eventually commit through this file. Stacking drivers like MD and DM use `blk_set_stacking_limits()`, `blk_stack_limits()`, and `queue_limits_stack_bdev()`. Queue-depth changes feed rq-qos via `blk_set_queue_depth()`.

## Risks
This file encodes a large amount of block-device geometry policy. Bad validation or stacking math can silently create misaligned I/O, impossible discard/zone limits, or inconsistent atomic-write promises. The split between `max_hw_*`, `max_user_*`, and effective `max_*` fields is subtle. The commit path assumes correct locking/freeze discipline; updating queue limits without it risks readers seeing partially transitioned state.

## Test/build signals
Build signals include many exported symbols used by drivers and mappers. Runtime validation comes from successful sysfs limit changes, sane read-ahead defaults, correct stacked-device alignment warnings, and working discard/zoned/integrity/atomic-write behavior. There are no local tests, so correctness is largely exercised by diverse storage configurations and driver bring-up paths.

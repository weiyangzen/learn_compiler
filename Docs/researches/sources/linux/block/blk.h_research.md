# Research: sources/linux/block/blk.h

## Purpose
`blk.h` is an internal block-layer umbrella header. It centralizes queue/request helper declarations, small hot-path inline helpers, and config-gated adapters used across the block subsystem. For this file set, it is the connective tissue that ties timeout handling, elevator scheduling, zone support, integrity, debugfs safety, and queue-entry logic together.

## Important APIs/data structures
- Core constants:
  - `BLK_DEF_MAX_SECTORS_CAP`
  - `BLK_MAX_TIMEOUT`
  - `BLK_MAX_REQUEST_COUNT`
  - `BLK_PLUG_FLUSH_SIZE`
- `struct blk_flush_queue`: internal flush sequencing state for request queues.
- Queue entry/lifetime helpers:
  - `blk_try_enter_queue()`
  - `bio_queue_enter()`
  - `blk_wait_io()`
  - `__blk_mq_unfreeze_queue()`, `blk_queue_start_drain()`, `__blk_freeze_queue_start()`
- Merge/splitting helpers:
  - `rq_mergeable()`
  - `blk_discard_mergable()`
  - `blk_rq_get_max_segments()`
  - `blk_queue_get_max_sectors()`
  - `bio_may_need_split()`
  - `__bio_split_to_limits()`
  - `get_max_segment_size()`
- Timeout declarations:
  - `blk_rq_timeout()`
  - `blk_add_timer()`
- Elevator integration declarations:
  - `elv_update_nr_hw_queues()`
  - `elevator_set_default()`
  - `elevator_set_none()`
- Zoned-device integration:
  - resource lifecycle declarations,
  - `bio_zone_write_plugging()`,
  - `blk_req_bio_is_zone_append()`,
  - endio/finish wrappers `blk_zone_bio_endio()` and `blk_zone_finish_request()`,
  - ioctl helpers for zone report/mgmt.
- Events and misc declarations:
  - disk event lifecycle APIs,
  - partition attribute helpers including timeout show/store,
  - block-device open/ioctl helpers,
  - debugfs locking helpers.
- Optimized request-ref helpers:
  - `req_ref_inc_not_zero()`
  - `req_ref_put_and_test()`
  - `req_ref_set()`
  - `req_ref_read()`
- Time helpers:
  - `blk_time_get_ns()`
  - `blk_time_get()`

## Control flow
- Queue-entry helpers provide the first layer of gating before submission:
  - `blk_try_enter_queue()` uses the live queue usage counter and power-management-only state to decide if entry is allowed under RCU.
  - `bio_queue_enter()` uses that fast path and falls back to `__bio_queue_enter()` if the queue is frozen/draining/PM blocked.
- Split/merge helpers are pure inline policy glue used by submit and scheduler code:
  - `__bio_split_to_limits()` chooses the appropriate split helper based on bio op.
  - `rq_mergeable()` and related helpers encode which request types are allowed to merge at all.
- Zoned support is mediated through inline wrappers:
  - if a completed bio is a zone management op, `blk_zone_bio_endio()` routes to `blk_zone_mgmt_bio_endio()`;
  - if a write bio was zone-plugged, it routes to `blk_zone_write_plug_bio_endio()`;
  - on request completion, `blk_zone_finish_request()` calls the zoned finish hook only when `RQF_ZONE_WRITE_PLUGGING` is set.
- Config gating is pervasive:
  - integrity, zoned-device support, ICQ support, request-failure injection, and lockdep all provide enabled implementations or inert stubs through this header.
- Debugfs locking helpers force NOIO context around `debugfs_mutex` so queue-frozen debugfs registration does not recurse into block I/O via reclaim.

## Dependencies
- Many subsystem headers: bio integrity, blk crypto, lockdep, memblock, timekeeping, Xen support.
- Request queue, request, and bio types from the block core.
- Optional subsystems controlled by `CONFIG_BLK_DEV_INTEGRITY`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_BLK_ICQ`, `CONFIG_FAIL_MAKE_REQUEST`, and `CONFIG_LOCKDEP`.

## Integration points
- Included broadly across block-layer source files. It declares or wraps functionality implemented in `blk-timeout.c`, `elevator.c`, `blk-zoned.c`, disk-events code, partition code, and other nearby modules.
- Provides the internal contract between the generic submit/completion paths and optional subsystem hooks like zoned plugging and integrity handling.
- Acts as the place where queue-freeze, debugfs, power-management, and request-reference rules become cheap inline checks available everywhere.

## Risks
- This header mixes declarations, hot-path inlines, and config stubs. Small semantic changes here propagate widely and can alter behavior across many call sites at once.
- Several helpers encode subtle invariants:
  - queue-entry under PM/freeze conditions,
  - mergeability exclusions for flush, zone append, passthrough, and atomic writes,
  - block timestamp caching via `current->plug`.
- Stubbed behavior can hide missing runtime tests. Code may compile without a config option while no longer exercising its intended feature path.

## Test/build signals
- Strong build signals come from numerous `#ifdef CONFIG_*` sections; this header is expected to compile cleanly across many kernel feature matrices.
- Integration signals include externally visible ioctl support, sysfs attributes, zoned completion behavior, timeout installation, and debugfs registration safety.
- `WARN_ON_ONCE()` usage in request-ref helpers and lockdep wrappers indicates the header is relied on for invariant checking, not just declarations.

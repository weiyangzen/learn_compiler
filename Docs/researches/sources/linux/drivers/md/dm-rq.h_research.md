# Research: sources/linux/drivers/md/dm-rq.h

## Purpose
`dm-rq.h` is the internal interface for request-based device-mapper support. It declares the clone-bio wrapper used by request cloning, request queue lifecycle helpers, requeue helpers, reserved-pool sizing, and sysfs compatibility hooks used by the mapped-device sysfs layer.

## Important APIs/Data Structures
- `struct dm_rq_clone_bio_info` embeds a cloned `struct bio` at the end of the allocation and stores the original bio plus `struct dm_rq_target_io *tio`. The layout depends on bioset `front_pad` allocation, so the embedded `clone` must remain last.
- `dm_mq_init_request_queue()` and `dm_mq_cleanup_mapped_device()` initialize and destroy blk-mq resources for a request-based mapped device.
- `dm_start_queue()` and `dm_stop_queue()` wrap blk-mq queue unquiesce/quiesce behavior.
- `dm_mq_kick_requeue_list()` exposes immediate requeue-list kicking.
- `dm_get_reserved_rq_based_ios()` returns the reserved request-based mempool size.
- `dm_attr_rq_based_seq_io_merge_deadline_show/store()` are retained for sysfs compatibility.

## Control Flow
This header has no executable control flow. Its declarations connect the DM table/core code, sysfs code, and request-based implementation. The most important flow implied by the header is bioset allocation with enough front padding for `dm_rq_clone_bio_info`; `dm-rq.c` later recovers this wrapper via `container_of()` from the embedded cloned bio.

## Dependencies
The header includes Linux bio and kthread headers and `dm-stats.h`, forward-declares `struct mapped_device`, and references `struct dm_table`, `struct request_queue`, and sysfs `ssize_t` signatures provided by surrounding kernel headers.

## Integration Points
- `dm-table.c` uses `offsetof(struct dm_rq_clone_bio_info, clone)` when constructing request-based biosets.
- `dm-sysfs.c` uses the deprecated merge-deadline show/store declarations.
- DM core code can start, stop, and kick request queues without depending on the implementation details in `dm-rq.c`.
- Request-based targets rely on the clone-bio wrapper during cloned request bio completion.

## Risks
- Changing `struct dm_rq_clone_bio_info` layout can break bioset front-pad assumptions and `container_of()` recovery.
- The header intentionally keeps `struct dm_rq_target_io` opaque; adding users outside `dm-rq.c` would increase coupling.
- Compatibility declarations must remain available while sysfs attributes still expose them.

## Test/Build Signals
- A successful build verifies all request-based and sysfs declarations match their definitions.
- Request-based I/O exercising cloned bios validates the embedded-bio front-pad layout.
- Sysfs attribute builds validate the show/store prototypes stay synchronized with `dm-sysfs.c`.

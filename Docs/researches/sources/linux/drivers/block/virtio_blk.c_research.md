# Research: sources/linux/drivers/block/virtio_blk.c

## Purpose
`virtio_blk.c` implements the guest-side virtio block driver. It negotiates virtio block features with a host, discovers virtqueues, translates Linux block requests into virtio block commands, handles completions and polling, exposes disk attributes such as serial and cache mode, and manages lifecycle events including probe, remove, suspend/resume, and device reset.

## Important APIs and data structures
- `struct virtio_blk` is the core per-device object. It stores the `virtio_device`, `gendisk`, `blk_mq_tag_set`, queue topology (`io_queues` and `vqs`), work item for config updates, and zoned-device metadata.
- `struct virtio_blk_vq` wraps a single virtqueue with its spinlock and name. Queueing and completion both synchronize on this lock.
- `struct virtblk_req` is the request-private payload attached to each blk-mq request. It embeds the virtio out header, the in header/status area, and the scatter-gather table used for DMA submission.
- `virtblk_setup_cmd()` translates Linux request operations into virtio block request types, including read/write, flush, discard, write zeroes, secure erase, zone operations, and driver-internal commands such as `GET_ID`.
- `virtio_queue_rq()` and `virtio_queue_rqs()` are the submission entrypoints from `blk-mq`; they prepare requests, map data SGs, enqueue them to the virtqueue, and kick notifications when needed.
- `virtblk_done()` and `virtblk_poll()` are the main completion paths, using either interrupt-driven completion or block-layer polling.
- `virtblk_read_limits()` and `virtblk_read_zoned_limits()` convert virtio config-space features into Linux `queue_limits`.
- `virtblk_probe()` and `virtblk_remove()` own device creation and teardown.

## Control flow
- Module initialization starts in `virtio_blk_init()`: it creates a per-CPU workqueue, registers a block major, and registers the `virtio_blk` driver with the virtio bus.
- On device discovery, `virtblk_probe()` validates config access, allocates an index for minor numbering, allocates `struct virtio_blk`, initializes the config-change work item, and calls `init_vq()` to size and create virtqueues.
- Probe then configures the `blk_mq_tag_set`, reads queue limits and optional zoned limits from virtio config space with `virtblk_read_limits()`, allocates the disk with `blk_mq_alloc_disk()`, applies read-only and cache capabilities, updates capacity, marks the device ready, optionally revalidates zones, and publishes the disk with `device_add_disk()`.
- Normal I/O submission starts at `virtio_queue_rq()` or `virtio_queue_rqs()`. `virtblk_prep_rq()` calls `virtblk_setup_cmd()` and `virtblk_map_data()`, starts the request, then `virtblk_add_req()` lays out SGs as `[outhdr][payload][inhdr]` in virtqueue order. On the last request in a batch, `virtqueue_kick_prepare()` decides whether a host notification is needed.
- Completion interrupts land in `virtblk_done()`, which drains used descriptors from the virtqueue, disables and reenables callbacks around the drain loop, and completes requests through blk-mq. Polling mode uses `virtblk_poll()` to harvest completions without interrupts and optionally batch blk-mq request completions.
- Special management requests reuse the same transport. `virtblk_get_id()` allocates a `REQ_OP_DRV_IN` request and executes a `VIRTIO_BLK_T_GET_ID` command; `virtblk_report_zones()` repeatedly issues `VIRTIO_BLK_T_ZONE_REPORT` requests and parses returned zone descriptors.
- Config-space change interrupts schedule `virtblk_config_changed_work()`, which refreshes capacity with `virtblk_update_capacity()`.
- Removal and power-management paths stop work and queues in a controlled order: `virtblk_remove()` flushes config work, deletes the disk, frees tags, resets the device, deletes virtqueues, and drops the disk; freeze/restore and reset handlers reuse `virtblk_freeze_priv()` and `virtblk_restore_priv()`.

## Dependencies
- This file depends on the virtio core for feature negotiation, config-space reads/writes, virtqueue discovery, queue kicks, and reset/device-ready lifecycle.
- It depends on the Linux block layer for `blk-mq` request allocation and completion, queue-limit publication, disk registration, request polling, and zoned block helpers.
- DMA and scatter-gather handling uses `sg_table`, `sg_alloc_table_chained()`, and `blk_rq_map_sg()`.
- Optional zoned-device support depends on `CONFIG_BLK_DEV_ZONED`; without it, zoned devices are rejected.
- Sysfs integration depends on device attributes for `serial` and `cache_type`.

## Integration points
- The driver binds to virtio devices with `VIRTIO_ID_BLOCK` through the `virtio_driver` table at the bottom of the file.
- It negotiates feature sets listed in `features[]` and `features_legacy[]`, including multiqueue, discard, write zeroes, secure erase, write cache control, and zoned block support.
- Block-layer integration is explicit through `virtio_mq_ops`, `virtblk_fops`, queue mapping, and the `device_add_disk()` publication step.
- Sysfs surfaces are exported through `serial` and `cache_type`, with `cache_type` availability tied to `VIRTIO_BLK_F_CONFIG_WCE`.
- Host configuration changes are reflected asynchronously via `virtblk_config_changed()`.

## Risks
- Submission and completion are lock-sensitive: each virtqueue is protected by a spinlock, and queue stopping/restarting on `-ENOSPC` relies on correct block-layer interaction.
- Feature/config handling is defensive but still host-trusting. Bad host values for zoned parameters, secure erase limits, or queue counts lead to probe failure or disabled features.
- Request encoding supports many operation types; mismatches between Linux request semantics and negotiated host features can show up as `BLK_STS_NOTSUPP` or silent capability downgrades.
- Suspend/reset paths free and recreate virtqueues. Any missed ordering around queue freeze/quiesce versus vq deletion could lose completions.
- Discard/write-zeroes/secure-erase setup allocates special payload buffers per request; error handling must consistently free them through `virtblk_cleanup_cmd()`.

## Test/build signals
- The file declares a complete loadable module with `module_init(virtio_blk_init)`, `module_exit(virtio_blk_fini)`, `MODULE_DEVICE_TABLE(virtio, id_table)`, and `MODULE_DESCRIPTION("Virtio block driver")`.
- The probe path has strong negative checks that act as build/runtime signals: missing config ops, zero MQ queue count, invalid zoned parameters, and zero secure-erase limits all hard-fail.
- `virtio_mq_ops` advertises support for single-request queueing, batched queueing, completion callbacks, queue mapping, and polling, which signals the intended block-layer integration shape.
- The file includes visible logging for capacity updates and invalid host reports, especially around zoned limits and feature inconsistencies.

# Research: sources/linux/drivers/iio/industrialio-buffer.c

## Purpose
- Implements IIO buffer setup, sysfs scan element control, buffer enable/disable sequencing, userspace read/write/poll paths, demuxing for per-buffer scan masks, and the newer per-buffer file-descriptor/DMABUF interface.
- Bridges IIO devices, buffer implementations, triggers, hardware FIFOs, and userspace ABI attributes such as `buffer0/enable`, `length`, `watermark`, scan element enables, and DMABUF ioctls.

## Important APIs/data structures
- `struct iio_dmabuf_priv` tracks an attached DMABUF, attachment, scatterlist, DMA direction, fence context, buffer block, reference count, and list entry.
- `struct iio_dma_fence` wraps `struct dma_fence` with an IIO DMABUF private pointer and deferred cleanup work.
- `struct iio_device_config` is the computed mode/watermark/scan-mask/scan-bytes/timestamp state used while changing active buffers.
- `struct iio_demux_table` describes memcpy ranges from the active compound scan layout into a specific buffer's requested layout.
- Exported APIs include `iio_buffer_init()`, `iio_pop_from_buffer()`, `iio_update_buffers()`, `iio_validate_scan_mask_onehot()`, `iio_push_to_buffers()`, `iio_push_to_buffers_with_ts_unaligned()`, `iio_buffer_signal_dmabuf_done()`, `iio_buffer_get()`, `iio_buffer_put()`, and `iio_device_attach_buffer()`.
- Sysfs attributes include buffer `length`, `enable`, `watermark`, `data_available`, `direction`, scan element `*_en`, `*_index`, `*_type`, and timestamp enable controls.

## Control flow
- Buffer allocation setup starts with `iio_device_attach_buffer()`, which references a buffer and stores it in the opaque attached-buffer array; the first attached buffer is also exposed as legacy `indio_dev->buffer`.
- During device registration, `iio_buffers_alloc_sysfs_and_mask()` derives mask length from channel scan indexes, builds each buffer's sysfs groups and scan mask, validates scan types, creates legacy groups for the first buffer, and registers the buffer ioctl handler.
- Userspace toggles scan elements while the buffer is inactive; `iio_scan_mask_set()` validates driver scan-mask rules and `available_scan_masks` before updating a buffer's mask.
- Enabling or disabling a buffer flows through `iio_update_buffers()`: lock device state, verify the combined configuration with `iio_verify_update()`, request per-buffer updates, disable current active buffers, activate/deactivate list entries, and re-enable with the new compound scan mask.
- `iio_enable_buffers()` applies active scan state, updates demux tables, runs setup ops, calls `update_scan_mode`, sets hardware FIFO watermark, enables each buffer, attaches trigger poll functions for triggered mode, and runs postenable.
- Read and write file operations wait on the buffer poll queue, respect nonblocking mode, check direction, optionally flush hardware FIFO data, and call buffer implementation `read` or `write` methods.
- `iio_push_to_buffers()` sends a full active scan to all active buffers; `iio_demux()` copies only requested fields into per-buffer bounce storage when a buffer mask differs from the compound active mask.
- The per-buffer fd path uses `IIO_BUFFER_GET_FD_IOCTL`; once opened, the new fd owns the buffer busy bit and can use read/write/poll plus DMABUF attach, detach, and enqueue ioctls.
- DMABUF enqueue creates an IIO dma-fence, waits for incompatible reservation-object fences, adds its own read/write fence, calls the buffer implementation `enqueue_dmabuf`, and signals completion later through `iio_buffer_signal_dmabuf_done()`.

## Dependencies
- Depends on IIO core opaque state, IIO trigger internals, IIO buffer implementation callbacks, sysfs attribute helpers, bitmap/list/kref/waitqueue primitives, character devices, anon inodes, polling, user-copy APIs, DMA-BUF, DMA fences, DMA reservation objects, and scatter-gather mapping.
- Relies on driver-provided `iio_buffer_access_funcs` for storage, removal, read/write, enable/disable, length/bytes-per-datum updates, DMABUF attach/detach/enqueue, and optional queue locking.
- Uses device setup callbacks from `struct iio_buffer_setup_ops` and device info callbacks such as `update_scan_mode`, `hwfifo_flush_to_buffer`, and `hwfifo_set_watermark`.

## Integration points
- Integrated by `industrialio-core.c` during `__iio_device_register()` and `iio_device_unregister()`.
- Triggered buffers integrate through `iio_trigger_attach_poll_func()` and `iio_trigger_detach_poll_func()` when the chosen mode is `INDIO_BUFFER_TRIGGERED`.
- Userspace ABI is exposed through sysfs buffer groups, legacy first-buffer groups, the main IIO character device, and anon per-buffer file descriptors.
- Hardware buffer providers and backend drivers can supply buffers through `iio_device_attach_buffer()` and implement the access callback table.
- DMABUF integration lets zero-copy-capable buffer implementations exchange memory with other kernel subsystems using fences for synchronization.

## Risks
- Multi-long `available_scan_masks` are explicitly fragile: terminator handling checks only the first long, and the code warns that wide masks are not fully supported.
- Buffer mode transitions have many rollback paths; IO errors during disable/enable can deactivate all buffers to leave the device in direct mode.
- Active scan mask ownership differs between static `available_scan_masks` and dynamically allocated compound masks, so cleanup must call `iio_free_scan_mask()` on the right paths.
- DMABUF lifetime is subtle because attachments, fences, reservation locks, async cleanup work, and queue locks interact; signaling avoids direct unref to prevent reservation-object deadlocks.
- Legacy character-device access and new per-buffer fd access are mutually excluded through busy bits, so incorrect busy-bit handling can break userspace access.
- Output buffers are rejected by `iio_update_buffers()` for the normal enable path, while cyclic DMABUF is allowed only for output buffers through the fd ioctl path.

## Test/build signals
- Build coverage should compile with `MODULE_IMPORT_NS("DMA_BUF")`, DMA-BUF headers, IIO core private headers, and all exported symbols.
- Sysfs testing should verify buffer groups, scan element naming/type strings, length and watermark constraints, readonly variants, and enable/disable errors when scan masks are empty or invalid.
- Runtime buffer tests should cover blocking and nonblocking read/write/poll, hardware FIFO flush behavior, triggered mode attach/detach, multiple active software buffers, demuxed masks, timestamp inclusion, and unregister wakeups.
- DMABUF tests should cover attach duplicate rejection, detach, enqueue fence signaling, nonblocking reservation-lock failures, invalid flags/sizes, cyclic restrictions, and cleanup on fd close.

# Research: sources/linux/drivers/scsi/virtio_scsi.c

## Purpose
`virtio_scsi.c` is the Linux virtio SCSI host bus adapter driver. It registers a virtio driver for `VIRTIO_ID_SCSI`, maps SCSI commands onto virtqueues, handles completions and control task-management functions, processes hotplug/change events, supports multiqueue and optional polling queues, and integrates with the SCSI mid-layer.

## Important APIs/Data Structures
- `struct virtio_scsi_cmd` is the per-command payload containing a SCSI command pointer, optional completion, request union, and response union.
- `struct virtio_scsi_vq` wraps a virtqueue with a spinlock.
- `struct virtio_scsi` is host-private state with the virtio device, event buffers, queue counts, blk-mq queue map counts, stop-events flag, control/event queues, and flexible request-queue array.
- `virtscsi_host_template` registers SCSI callbacks: queue command, polling, request commit, queue-depth change, abort, device reset, timeout handling, device init, and blk-mq mapping.
- `virtio_scsi_driver` registers virtio feature negotiation, probe, remove, and PM callbacks.
- Module-level `virtscsi_cmd_cache` and `virtscsi_cmd_pool` provide emergency command objects for control/TMF paths.

## Control Flow
Module init creates a command cache and mempool, then registers the virtio driver. Probe reads virtio configuration, allocates a `Scsi_Host` sized for the negotiated request queue count, initializes virtqueues, sets SCSI host limits, enables T10 PI support when available, registers the host, marks the virtio device ready, posts event buffers, and scans the host.

Normal I/O enters `virtscsi_queuecommand()`. The driver picks a request virtqueue from the blk-mq hardware queue tag, initializes a virtio SCSI command header and CDB, builds scatterlists for request header, data-out, response header, data-in, and protection information when configured, then adds the command to the virtqueue. Completion callbacks drain buffers from a virtqueue under lock and call `virtscsi_complete_cmd()`, which translates virtio response codes into SCSI result bytes, copies sense data, sets residuals, and calls `scsi_done()`.

Error handling uses `virtscsi_abort()` and `virtscsi_device_reset()` to allocate a control command from the mempool, submit a TMF to the control queue, wait for completion, and poll request queues once to close the race with independent interrupts. Event handling posts fixed event buffers on the event queue; completions schedule work that handles transport reset, parameter changes, missed events, rescans, and hot-unplug.

## Dependencies
- Virtio core APIs for feature negotiation, configuration reads/writes, virtqueue allocation, callbacks, buffer submission, reset, and driver registration.
- Linux SCSI mid-layer, blk-mq, blk integrity/T10 PI, mempool, slab cache, workqueue, DMA annotations, and CPU/queue affinity helpers.
- Virtio SCSI protocol definitions from `<linux/virtio_scsi.h>`.
- `sd.h` for disk timeout and retry constants used during hot-unplug inquiry.

## Integration Points
- Registered as a virtio driver matching `VIRTIO_ID_SCSI`.
- Exposes a SCSI host named "Virtio SCSI HBA" with proc name `virtio_scsi`.
- Uses SCSI scanning/removal/rescan APIs for hotplug events.
- Uses blk-mq queue maps for default and optional polling hardware queues.
- PM freeze removes virtqueues; restore recreates them, marks the device ready, and reposts event buffers.

## Risks
- Virtqueue locking and callback enable/disable loops must prevent lost completions while avoiding deadlocks with SCSI completion.
- TMF completion races are handled by polling request queues; changes to interrupt mode or queue layout must preserve that guarantee.
- Hotplug handling uses asynchronous work and a `stop_events` flag; remove/freeze paths must cancel work before buffers or host state disappear.
- Queue count calculations reserve control and event queues and may create polling queues without callbacks; blk-mq mapping must stay consistent with virtqueue order.
- Integrity payload layout depends on feature negotiation and direction; wrong scatterlist ordering would break T10 PI I/O.
- This snapshot shows an apparent duplicated function line around `virtio_scsi_init_hdr()` and an unmatched brace in the displayed `virtscsi_init()` excerpt, which should be checked by compilation in this tree.

## Test/Build Signals
- Build should cover `CONFIG_BLK_DEV_INTEGRITY` on and off, and PM sleep support on and off.
- Module init failure paths should destroy both mempool and kmem cache.
- Probe success reports queue split among default/read/poll queues and should lead to `scsi_scan_host()`.
- Functional validation should include normal read/write, queue-depth changes, abort TMF, logical-unit reset TMF, hot add/remove events, missed-event rescans, polling queues, and freeze/restore.

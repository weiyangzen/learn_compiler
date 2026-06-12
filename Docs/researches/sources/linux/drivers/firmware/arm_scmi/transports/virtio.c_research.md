# Research: sources/linux/drivers/firmware/arm_scmi/transports/virtio.c

## Purpose
`virtio.c` implements SCMI over the VirtIO SCMI device. It uses one command virtqueue and optionally one event virtqueue, with SCMI MSG buffers carried in virtqueue descriptors.

## Important APIs/Data Structures
`struct scmi_vio_channel` stores a virtqueue, SCMI channel info, free and pending message lists, deferred TX worker/workqueue, channel role, max message count, lock, shutdown completion, and refcounted users.

`struct scmi_vio_msg` stores request/input MSG buffers, list linkage, RX length, max length, polling index/status, polling lock, and refcounted users.

`enum poll_states` tracks non-polled, polling, polling-done, and poll-timeout states.

`scmi_virtio_ops` implements channel availability/setup/free, max message query, send, fetch response/notification, mark-txdone, and poll-done.

`scmi_virtio_desc` sets a long RX timeout for non-realtime VirtIO devices and uses MSG payload helpers.

## Control Flow
VirtIO probe enforces a singleton device, discovers TX and optional RX virtqueues, initializes channel objects and queue capacities, publishes `scmi_vdev`, marks the virtio device ready, and registers the SCMI platform transport driver.

SCMI channel setup allocates message pools sized by the virtqueue capacity. RX messages are fed as input buffers; TX messages are held on a free list. TX setup also creates a deferred workqueue used by polling races.

Sending obtains a free message, prepares SCMI MSG request/response buffers, binds polled messages to `xfer->priv`, adds scatterlists to the TX virtqueue, and kicks the device.

Virtqueue callbacks dequeue completed buffers, invoke SCMI core RX callback with the input header and message pointer, then either refuel RX queues or return TX messages to the free list. Polling can prefetch unrelated buffers, queues them to a pending list, and uses deferred work to process them without spinning indefinitely.

## Dependencies
The file depends on Linux virtio core, `virtio_scmi.h`, SCMI MSG helper ops, platform driver registration through SCMI transport macros, spinlocks, refcounts, completions, and workqueues.

## Integration Points
It binds to VirtIO device ID `VIRTIO_ID_SCMI` and SCMI platform compatible `arm,scmi-virtio`. Optional feature `VIRTIO_SCMI_F_P2A_CHANNELS` enables the RX/event queue.

## Risks
Message ownership is concurrency-heavy because IRQ callbacks, polling loops, timeout cleanup, and channel teardown can interleave. Timed-out messages are not forcibly reused until returned by the device, so a broken backend can exhaust the free list. Only one SCMI VirtIO device is allowed. Strict VirtIO 1.x compliance can reject legacy backends when configured.

## Test/Build Signals
Build with `CONFIG_ARM_SCMI_TRANSPORT_VIRTIO`, including atomic and version-compliance variants. Runtime signals include successful virtqueue discovery, correct max-message sizing, successful platform driver registration, TX/RX callback delivery, polling completion without message leaks, free-list recovery after late replies, and clean `virtio_break_device()`/reset teardown.

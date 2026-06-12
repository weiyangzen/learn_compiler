# Research: sources/linux/drivers/s390/virtio/virtio_ccw.c

## Purpose
Implements the s390 CCW transport for virtio devices, including virtqueue setup, feature/config/status operations, interrupt indicator registration, CCW device online/offline handling, and auto-online filtering.

## Important APIs/Data Structures
Key structures are `struct virtio_ccw_device`, `struct vcdev_dma_area`, `struct virtio_ccw_vq_info`, legacy and modern virtqueue info blocks, `struct virtio_feature_desc`, `struct virtio_thinint_area`, `struct virtio_rev_info`, and `struct airq_info`. The virtio-facing API is `virtio_ccw_config_ops`; the channel-subsystem API is `virtio_ccw_driver`. CCW command constants include `CCW_CMD_SET_VQ`, `CCW_CMD_READ_FEAT`, `CCW_CMD_WRITE_FEAT`, `CCW_CMD_READ_CONF`, `CCW_CMD_WRITE_CONF`, `CCW_CMD_WRITE_STATUS`, `CCW_CMD_READ_STATUS`, and `CCW_CMD_SET_VIRTIO_REV`.

## Control Flow
Module init parses the `no_auto` bus-id list, allocates adapter-interrupt summary indicators, and registers a CCW driver. Probe installs the interrupt handler and may asynchronously set the CCW device online. Online allocation creates `virtio_ccw_device`, DMA command state, locks, waitqueues, and a `virtio_device`, negotiates the highest supported transport revision, and registers with virtio core. Virtqueue discovery reads queue configuration, creates vrings, registers queue DMA addresses, and then registers legacy or adapter interrupt indicators. Config, feature, status, and reset operations all issue serialized CCW I/O through `ccw_io_helper`.

## Dependencies
Depends on s390 channel I/O APIs, CCW device support, virtio core and vring helpers, KVM s390 notification hypercall, adapter interrupts, DMA helpers, async probing, module parameters, and architecture constants for bus-id parsing.

## Integration Points
The file binds CCW devices with id `0x3832` to Linux virtio devices. It supplies virtio config operations to upper virtio drivers, uses KVM hypercalls for queue notification, uses adapter interrupts or classic indicators for callbacks, and reports config changes through `virtio_config_changed`.

## Risks
CCW I/O is serialized by `io_lock` and completion is tracked in `curr_io`; missed wakeups or wrong intparm flags would stall operations. Adapter-interrupt allocation can fail and must fall back to legacy indicators. Hot unplug sets `device_lost` and must break virtio devices before unregistering. Revision negotiation changes feature width and queue layout, so legacy and modern paths must remain compatible.

## Test/Build Signals
Build under s390 guest configuration with virtio and channel I/O enabled. Runtime signals include auto-online obeying `no_auto`, successful transport revision negotiation, virtqueue creation/deletion, feature read/write, config get/set, status reset/read/write, queue notifications, adapter interrupt fallback, and clean offline/remove after hot unplug.

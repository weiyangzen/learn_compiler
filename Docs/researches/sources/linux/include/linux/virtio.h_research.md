# Research: sources/linux/include/linux/virtio.h

## Purpose
Defines the core virtio driver-facing abstractions: virtqueues, virtio devices, virtio drivers, feature storage, admin commands, queue operations, device registration, reset/config notifications, and DMA mapping helpers.

## Important APIs/Data Structures
Key structures are `virtqueue`, `virtio_admin_cmd`, `virtio_device`, `virtio_driver`, and `virtio_map`. APIs add buffers and scatterlists, kick/notify queues, fetch used buffers, manage callbacks, reset or resize queues, register/unregister devices and drivers, iterate virtqueues, handle config changes, freeze/restore/reset devices, and map/unmap DMA for queue buffers.

## Control Flow
A transport registers a `virtio_device`; a matching `virtio_driver` validates features, probes, discovers virtqueues, adds buffers, kicks queues, processes callbacks, and removes or resets the device when needed. Mapping helpers route buffer DMA through either normal DMA devices or custom map ops.

## Dependencies
Includes types, scatterlist, spinlock, device model, module device tables, GFP, DMA mapping, completion, and virtio feature helpers. It depends on `virtio_config.h` for transport ops through forward-declared types and on vring implementations for queue mechanics.

## Integration Points
Used by all virtio transports and drivers, including PCI, MMIO, vDPA, VDUSE, block, net, console, scsi, and balloon devices.

## Risks
Virtqueue buffer ownership and callback synchronization are concurrency-critical. Feature arrays must match driver-advertised feature tables. Reset and broken-queue handling must prevent use-after-free or lost notifications. DMA mapping quirks differ across legacy, modern, and platform-access devices.

## Test/Build Signals
Build signals are broad virtio transport and device driver compilation. Runtime tests should cover feature negotiation, queue add/get/kick, callback disable/enable, queue reset/resize, DMA mapping, suspend/resume, config changes, and hot-unplug.

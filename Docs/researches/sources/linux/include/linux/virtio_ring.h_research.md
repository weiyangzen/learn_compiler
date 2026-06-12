# Research: sources/linux/include/linux/virtio_ring.h

## Purpose
Declares virtio ring creation, deletion, interrupt, notification, and transport-feature helpers plus barrier wrappers for weak versus strong ordering. It is the public interface to vring-based virtqueue implementations.

## Important APIs/Data Structures
Exports `virtio_mb`, `virtio_rmb`, `virtio_wmb`, `virtio_store_mb`, `vring_create_virtqueue`, `vring_create_virtqueue_map`, `vring_new_virtqueue`, `vring_del_virtqueue`, `vring_transport_features`, `vring_interrupt`, and `vring_notification_data`.

## Control Flow
A transport creates vring virtqueues with DMA addresses, alignment, callbacks, and optional mapping metadata. Drivers submit buffers through virtqueue APIs from `virtio.h`; device interrupts call `vring_interrupt`; teardown calls `vring_del_virtqueue`. Barrier helpers enforce descriptor/avail/used ordering depending on platform requirements.

## Dependencies
Includes architecture barriers, virtio core, irqreturn, and virtio ring uapi definitions. It depends on vring implementation code, DMA allocation, interrupt handling, and transport feature negotiation.

## Integration Points
Used by virtio PCI/MMIO/vDPA transports and any code constructing standard split or packed virtqueues backed by vrings.

## Risks
Memory ordering is fundamental; using the wrong barrier mode can lose descriptors or completions. Queue size, alignment, and DMA addresses must match device expectations. Interrupt handlers must tolerate spurious or broken queues.

## Test/Build Signals
Build signals are all vring-based virtio transport builds. Runtime tests should cover queue creation/deletion, descriptor submission and completion, notification data, interrupts, weak-barrier architectures, packed/split feature negotiation, and teardown races.

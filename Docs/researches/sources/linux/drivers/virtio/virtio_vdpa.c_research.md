# Research: sources/linux/drivers/virtio/virtio_vdpa.c

## Purpose
This file is the vDPA-to-virtio bus bridge. It wraps a `vdpa_device` as a `virtio_device`, implements virtio config operations by forwarding to vDPA config ops, creates vrings for vDPA queues, and registers the resulting virtio device so ordinary virtio drivers can bind.

## Important APIs/data structures
`struct virtio_vdpa_device` embeds `struct virtio_device`, points to the backing `vdpa_device`, and stores feature state. The main operation table is `virtio_vdpa_config_ops`, covering config get/set/generation/status/reset, queue discovery/deletion, feature get/finalize, bus name, and queue affinity. Queue setup uses vDPA callbacks, `vring_create_virtqueue_map()`, `virtqueue_get_desc_addr()`, `virtqueue_get_avail_addr()`, `virtqueue_get_used_addr()`, and `vring_interrupt()`.

## Control flow
Probe allocates a wrapper, sets the virtio parent device from the vDPA map or DMA map device, installs release/config callbacks, copies device and vendor ids from vDPA ops, registers the virtio device, and stores driver data. Feature negotiation calls `vring_transport_features()` before forwarding negotiated features to `vdpa_set_features()`.

Queue discovery creates optional affinity masks, skips unnamed queues, and calls `virtio_vdpa_setup_vq()` for each named queue. Setup validates the queue index, selects notification mode including `VIRTIO_F_NOTIFICATION_DATA` when `kick_vq_with_data` exists, rejects already-ready queues, obtains size/alignment/map, creates a vring, configures vDPA callback, queue size, descriptor/driver/device addresses, initial queue state, and marks the queue ready. Removal unregisters the virtio device; queue deletion marks queues not ready and deletes the vring.

## Dependencies
The file depends on the vDPA core API, virtio core/config/ring APIs, CPU affinity mask helpers, cpumask allocation, and module vDPA driver registration.

## Integration points
It registers a `vdpa_driver` named `virtio_vdpa`. It is a direct consumer of `virtio_ring.c` APIs and a provider of `virtio_config_ops` to normal virtio drivers. vDPA device drivers provide the concrete `vdpa_config_ops` implementation.

## Risks
The bridge assumes required vDPA ops are present; missing optional ops are handled only where checked. Notification-data negotiation is cleared if the vDPA backend lacks `kick_vq_with_data`. Queue setup must unwind by clearing ready state and deleting vrings on any address/state error. Affinity handling uses queue loop indexes and queue indexes carefully; mismatches can degrade IRQ placement.

## Test/build signals
Build with vDPA and virtio support. Runtime signals include successful vDPA probe creating a child virtio device, queue ready/address/state programming without warnings, virtio driver binding to the child device, config and queue callbacks firing, and clean unregister on vDPA removal.

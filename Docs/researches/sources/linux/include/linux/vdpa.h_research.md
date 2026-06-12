# Research: sources/linux/include/linux/vdpa.h

## Purpose
Defines the vDPA device model interface, bridging virtio semantics to vendor or software datapaths that can be driven by vhost, virtio, or management tooling. It describes device state, virtqueue state, callbacks, memory mappings, config operations, and management device registration.

## Important APIs/Data Structures
Important structures are `vdpa_callback`, `vdpa_notification_area`, split and packed `vdpa_vq_state`, `vdpa_device`, `vdpa_iova_range`, `vdpa_dev_set_config`, `vdpa_map_file`, `vdpa_config_ops`, `vdpa_driver`, `vdpa_mgmtdev_ops`, and `vdpa_mgmt_dev`. APIs allocate/register/unregister vDPA devices and drivers, manage driver data, get mapping tokens, reset devices, set features with locking, set status, and register management devices.

## Control Flow
A parent or management device creates a `vdpa_device` with config and map ops, registers it, and exposes virtio-compatible operations. Consumers set virtqueue addresses, sizes, callbacks, readiness, state, features, status, config space, and DMA/IOTLB mappings. Management ops can create or remove devices and validate net configuration.

## Dependencies
Includes kernel/device/interrupt, virtio, vhost IOTLB, virtio net/block, and Ethernet headers. It depends on virtio feature/config semantics, vhost memory translation, DMA mapping, eventfd callbacks, and the device model.

## Integration Points
Sits between hardware or software vDPA providers, vhost-vdpa userspace interfaces, virtio core concepts, net/block virtio config formats, and management tooling that creates devices from parent hardware.

## Risks
The callback table is large and optionality is nuanced; missing required ops can fail late. Feature negotiation and status changes need `cf_lock` and lifecycle ordering. DMA mapping, ASID, and group mapping mistakes can expose memory incorrectly. Reset compatibility flags preserve historical behavior and must be handled deliberately.

## Test/Build Signals
Build signals include vDPA providers, vhost-vdpa, and virtio users. Runtime tests should cover device registration, feature negotiation, split and packed queue state, IOTLB set/incremental map/unmap, reset and suspend/resume, management create/delete, and net config validation.

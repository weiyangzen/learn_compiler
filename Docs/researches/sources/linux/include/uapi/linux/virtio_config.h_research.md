# Research: sources/linux/include/uapi/linux/virtio_config.h

## Purpose

`virtio_config.h` defines generic virtio status bits and transport feature bits shared by virtio devices. It is a foundational UAPI header for feature negotiation and driver/device state progression.

## Important APIs/Data Structures

- Status bits: `VIRTIO_CONFIG_S_ACKNOWLEDGE`, `DRIVER`, `DRIVER_OK`, `FEATURES_OK`, `NEEDS_RESET`, and `FAILED`.
- Transport feature range: `VIRTIO_TRANSPORT_F_START` through `VIRTIO_TRANSPORT_F_END`.
- Legacy feature bits: `VIRTIO_F_NOTIFY_ON_EMPTY` and `VIRTIO_F_ANY_LAYOUT` unless `VIRTIO_CONFIG_NO_LEGACY` is defined.
- Modern/common feature bits: `VIRTIO_F_VERSION_1`, `VIRTIO_F_ACCESS_PLATFORM`, `VIRTIO_F_RING_PACKED`, `VIRTIO_F_IN_ORDER`, `VIRTIO_F_ORDER_PLATFORM`, `VIRTIO_F_SR_IOV`, `VIRTIO_F_NOTIFICATION_DATA`, `VIRTIO_F_NOTIF_CONFIG_DATA`, `VIRTIO_F_RING_RESET`, and `VIRTIO_F_ADMIN_VQ`.
- Userspace compatibility alias: `VIRTIO_F_IOMMU_PLATFORM` maps to `VIRTIO_F_ACCESS_PLATFORM` outside the kernel.

## Control Flow

Virtio drivers update the status byte in a standard progression: acknowledge device, indicate driver presence, negotiate features, set `FEATURES_OK`, configure queues/device-specific state, then set `DRIVER_OK`. On unrecoverable failure, the driver sets `FAILED`; devices can request reset with `NEEDS_RESET`. Feature bits are negotiated before using dependent transport or device behavior.

## Dependencies

The header includes `<linux/types.h>`. It is included by many device-specific virtio UAPI headers to share status and feature definitions.

## Integration Points

- Used by virtually all virtio device headers in this work item.
- vhost and vDPA also refer to these feature bits when mirroring virtio device status and negotiation.
- Transport implementations reserve feature bits in the declared transport range.

## Risks

`VIRTIO_F_ACCESS_PLATFORM` has reverse-polarity compatibility semantics documented in comments: clear means the device has a DMA bypass quirk, set means platform DMA tools are used. Legacy guards alter which symbols are exposed. New transport feature bits must stay inside the reserved range and avoid collisions.

## Test/Build Signals

Build validation should compile all dependent virtio headers. Runtime tests should verify status state sequencing, feature negotiation failure behavior, legacy alias compatibility, packed-ring negotiation, per-queue reset support, and admin virtqueue negotiation.

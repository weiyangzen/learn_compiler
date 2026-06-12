# Research: sources/linux/include/uapi/linux/virtio_ring.h

## Purpose
Defines the virtqueue ring memory layout shared by virtio drivers and devices. It covers split rings, packed rings, descriptor flags, alignment rules, event suppression, and helper macros for event fields.

## Important APIs/data structures
Key exports are descriptor flags `VRING_DESC_F_*`, packed event flags, ring feature bits `VIRTIO_RING_F_INDIRECT_DESC` and `VIRTIO_RING_F_EVENT_IDX`, alignment constants, `struct vring_desc`, `vring_avail`, `vring_used_elem`, `vring_used`, `vring`, `vring_packed_desc_event`, and `vring_packed_desc`.

## Control flow
Producers place descriptors in available rings or packed descriptors, devices consume them and publish used elements, and both sides use flags/event indices to suppress or request notifications.

## Dependencies
It includes `linux/types.h` and `linux/virtio_types.h` for exact integer and virtio-endian field types.

## Integration points
This is the shared foundation for every virtio device-specific header in this group, because all payloads move through virtqueues using this layout.

## Risks
Alignment, wrap-counter, event-index, and endian mistakes cause data corruption or lost interrupts. Flexible ring arrays require careful allocation size calculations.

## Test/build signals
Strong signals include virtqueue unit tests, split and packed ring device smoke tests, indirect descriptor coverage, event suppression tests, and stress tests for wrap-around behavior.

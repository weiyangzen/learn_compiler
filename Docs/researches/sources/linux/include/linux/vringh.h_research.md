# Research: sources/linux/include/linux/vringh.h

## Purpose
This header defines host-side helpers for accessing virtio vrings owned by another entity. It abstracts descriptor parsing, iovec construction, data copy, completion, notification decisions, endian conversion, and optional vhost IOTLB address translation.

## Important APIs/data structures
- `struct vringh` stores vring properties, indices, feature-derived behavior, the vring itself, optional IOTLB, lock, and notify callback.
- `struct vringh_config_ops` lets virtio drivers find and delete host vrings.
- `struct vringh_range` represents address translation bounds and offsets.
- `struct vringh_iov` and `struct vringh_kiov` track userspace and kernel iovec progress, including consumed bytes and allocation flag.
- APIs are split into user, kernel, and IOTLB variants: init, get descriptor, pull/push data, complete used descriptors, enable/disable notification, and need-notify checks.
- Endian helpers convert virtio 16/32/64-bit values according to vring mode.

## Control flow
A host initializes `vringh` with feature bits and vring memory. It repeatedly gets the next available descriptor chain into readable and writable iovecs, copies data in or out, completes the descriptor head with a used length, and checks whether a notification should be sent. IOTLB variants translate guest addresses through vhost mappings before data access.

## Dependencies
The header depends on UAPI virtio ring structures, virtio byte-order helpers, `uio` iovec types, slab allocation, spinlocks, barriers, and optional vhost IOTLB/dma-direction types.

## Integration points
Vhost, virtio drivers needing host-side vring access, and devices using kernel or userspace ring memory integrate here. The notify callback bridges completed buffers back to the guest/device event mechanism.

## Risks
The vring may contain user pointers, so user variants must preserve access checks and range validation. IOV reset mutates base/len fields back after consumption; misuse can corrupt scatter-gather state. Endian and weak-barrier settings must match negotiated virtio features. IOTLB access must be synchronized with the supplied lock.

## Test/build signals
Build with and without `CONFIG_VHOST_IOTLB`. Runtime signals include descriptor-chain parsing, indirect and event-index feature handling, user/kernel copy paths, IOTLB translation misses, notification suppression, and endian correctness on legacy virtio.

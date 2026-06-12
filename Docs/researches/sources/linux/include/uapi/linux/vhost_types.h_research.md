# Research: sources/linux/include/uapi/linux/vhost_types.h

## Purpose

`vhost_types.h` defines the shared payload structures and feature constants used by `vhost.h` ioctls. It separates data layout from ioctl-number declarations for in-kernel virtio accelerator configuration.

## Important APIs/Data Structures

- Virtqueue state and fd structures: `struct vhost_vring_state`, `vhost_vring_file`, `vhost_vring_addr`, `vhost_worker_state`, and `vhost_vring_worker`.
- IOTLB messaging: `struct vhost_iotlb_msg`, `vhost_msg`, and `vhost_msg_v2`, with access flags and message types for miss/update/invalidate/access-fail/batch begin/end.
- Feature arrays: `struct vhost_features_array` with a counted flexible array of 64-bit feature words.
- Memory table ABI: `struct vhost_memory_region`, `VHOST_PAGE_SIZE`, and `struct vhost_memory`.
- vhost-scsi ABI: `VHOST_SCSI_ABI_VERSION` and `struct vhost_scsi_target`.
- vhost-vDPA ABI: `struct vhost_vdpa_config` and `struct vhost_vdpa_iova_range`.
- Feature bits: `VHOST_F_LOG_ALL`, `VHOST_NET_F_VIRTIO_NET_HDR`, and backend feature flags such as IOTLB v2, batching, ASID, suspend/resume, enable-after-driver-ok, descriptor ASID, and persistent IOTLB.

## Control Flow

These structures are filled by userspace and passed to ioctls declared in `vhost.h`. Vring setup uses `index` to select a queue, then supplies ring size, addresses, base, fds, worker IDs, or enablement values. IOTLB messages flow over backend communication channels and can be batched. Memory tables are variable-length arrays installed as a whole through `VHOST_SET_MEM_TABLE`.

## Dependencies

The header includes `<linux/types.h>`, `<linux/compiler.h>`, `<linux/virtio_config.h>`, and `<linux/virtio_ring.h>`. It uses Linux UAPI fixed-width types, flexible arrays, and virtio ring/config constants.

## Integration Points

- `vhost.h` ioctl macros consume all major structures in this file.
- vhost-net, vhost-scsi, vhost-vsock, and vhost-vDPA share the generic vring/memory/IOTLB structures.
- IOTLB v2 adds address-space identifiers for integrations with vDPA and multi-address-space devices.
- Feature arrays support devices whose feature space exceeds a single `__u64`.

## Risks

Address fields are userspace-provided and must be aligned as specified: used ring address 32-bit aligned, available ring address 16-bit aligned, memory regions 4K aligned. Flexible arrays require correct allocation size and `count`/`nregions` values. IOTLB batch begin/end are hints and do not guarantee atomic mapping changes. SCSI ABI version comments indicate backward-compatibility constraints.

## Test/Build Signals

Build checks should validate UAPI inclusion and struct layout across 32-bit and 64-bit builds. Runtime tests should install memory tables with multiple regions, set vring addresses and fds, exercise IOTLB update/invalidate/batch messages, query feature arrays, and verify vhost-scsi ABI compatibility.

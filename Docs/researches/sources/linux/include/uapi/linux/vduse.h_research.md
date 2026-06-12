# Research: sources/linux/include/uapi/linux/vduse.h

## Purpose
`vduse.h` defines the userspace ABI for VDUSE, a framework for implementing virtio devices in userspace and attaching them through vDPA. It covers the control device `/dev/vduse/control`, per-device character devices `/dev/vduse/$NAME`, virtqueue setup, IOTLB/IOVA mapping, eventfd kicks, interrupt injection, and request/response messages exchanged by read/write.

## Important APIs/Data Structures
The ioctl base is `VDUSE_BASE` (`0x81`). API versions are `VDUSE_API_VERSION` and `VDUSE_API_VERSION_1`, with version 1 adding virtqueue groups and ASID support. Control-device ioctls include `VDUSE_GET_API_VERSION`, `VDUSE_SET_API_VERSION`, `VDUSE_CREATE_DEV`, and `VDUSE_DESTROY_DEV`. `struct vduse_dev_config` carries name, vendor/device IDs, virtio features, virtqueue count/alignment, group and address-space counts, config size, and trailing config bytes.

Per-device structures include `vduse_iotlb_entry`, `vduse_config_data`, `vduse_vq_config`, split and packed virtqueue state structs, `vduse_vq_group_asid`, `vduse_vq_info`, `vduse_vq_eventfd`, `vduse_iova_umem`, `vduse_iova_info`, and `vduse_iotlb_entry_v2`. Ioctls cover feature retrieval, config update, config IRQ injection, queue setup/info/kickfd/IRQ operations, IOTLB file lookup, userspace memory registration, IOVA info lookup, and ASID-aware FD lookup. Read/write messages use `enum vduse_req_type`, `struct vduse_dev_request`, and `struct vduse_dev_response` with result codes `VDUSE_REQ_RESULT_OK` and `VDUSE_REQ_RESULT_FAILED`.

## Control Flow
Userspace negotiates API version, creates a device on the control node, opens `/dev/vduse/$NAME`, sets up all virtqueues before attaching to the vDPA bus, registers or queries IOTLB mappings, assigns kick eventfds, and then services control requests from `read(2)` by writing matching responses. Queue kicks notify userspace to consume available descriptors, while injected queue/config IRQs notify the virtio driver.

## Dependencies
The header includes `<linux/types.h>` for fixed-width UAPI types. Semantically it depends on virtio feature/status semantics, vDPA attachment, eventfd behavior, file-descriptor based IOVA mapping, and userspace/kernel memory mapping rules.

## Integration Points
VDUSE integrates userspace device backends with kernel vDPA and virtio drivers. The header is used by device-emulation daemons, management tools that create/destroy devices, IOTLB/memory backends, and virtqueue event loops.

## Risks
Important risks include API-version mismatch, failure to zero reserved fields, page-alignment requirements for `vduse_iova_umem.uaddr`, ASID/group fields being valid only with version 1, and inclusive IOVA ranges using `[start, last]`. The request/response protocol requires matching `request_id`; lost or mismatched responses can stall device operation. Flexible trailing buffers in device config and config updates need careful size validation.

## Test/Build Signals
Signals include building a userspace VDUSE backend, version negotiation tests, create/destroy device tests, virtqueue setup before vDPA attachment, IOTLB register/get/deregister tests, eventfd kick tests, IRQ injection tests, and request/response loop tests that exercise status, VQ state, IOTLB update, and VQ-group-ASID requests.

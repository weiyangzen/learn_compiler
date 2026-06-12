# Research: sources/linux/include/uapi/linux/vhost.h

## Purpose

`vhost.h` defines the ioctl numbers and command protocol for in-kernel virtio accelerators. It is the userspace control ABI used by hypervisors to configure vhost devices, virtqueues, memory tables, eventfds, backend links, vhost-vDPA devices, worker threads, and backend features.

## Important APIs/Data Structures

- Global constants: `VHOST_VIRTIO` ioctl type and `VHOST_FILE_UNBIND`.
- Base lifecycle ioctls: `VHOST_GET_FEATURES`, `VHOST_SET_FEATURES`, `VHOST_SET_OWNER`, `VHOST_RESET_OWNER`, `VHOST_SET_MEM_TABLE`, `VHOST_SET_LOG_BASE`, and `VHOST_SET_LOG_FD`.
- Worker ioctls: `VHOST_NEW_WORKER`, `VHOST_FREE_WORKER`, `VHOST_ATTACH_VRING_WORKER`, `VHOST_GET_VRING_WORKER`, and fork-owner controls.
- Virtqueue setup ioctls: `VHOST_SET_VRING_NUM`, `ADDR`, `BASE`, `GET_VRING_BASE`, endian controls, eventfd controls, and busyloop timeout controls.
- Backend-specific ioctls: `VHOST_NET_SET_BACKEND`, vhost-scsi endpoint/event ioctls, vhost-vsock guest CID/running ioctls, and extensive vhost-vDPA status/config/IOVA/ASID/queue/group/suspend/resume ioctls.
- Extended features: `VHOST_GET_FEATURES_ARRAY` and `VHOST_SET_FEATURES_ARRAY`.

## Control Flow

The typical setup sequence starts with `VHOST_SET_OWNER`, feature negotiation, memory table installation, vring size/address/base setup, and eventfd binding for kick/call/error. Backend-specific setup then attaches a tap/raw socket, SCSI target, vsock CID, or vDPA config. Teardown reverses bindings, retrieves vring base if migration is needed, unbinds backends with `-1`, and resets owner. vhost-vDPA adds status, config-space access, queue enablement, ASID binding, suspend/resume, and descriptor-group discovery.

## Dependencies

The header includes `vhost_types.h`, `<linux/types.h>`, and `<linux/ioctl.h>`. Most ioctl payload structures are defined in `vhost_types.h`, while feature bits depend conceptually on generic virtio feature negotiation from `virtio_config.h`.

## Integration Points

- Hypervisors use this ABI to reduce guest virtio data-path exits by delegating virtqueue processing to kernel vhost drivers.
- `vhost_types.h` supplies memory, vring, IOTLB, SCSI, vDPA, and feature-array payloads.
- vhost-net integrates with tap/raw socket fds, vhost-scsi with target identifiers, vhost-vsock with guest CIDs, and vhost-vDPA with hardware or mediated virtio devices.
- Eventfd integration is central for guest-to-host kicks and host-to-guest callbacks.

## Risks

Most ioctls require ownership to be set first, and some parameters cannot be changed while queues are active. Incorrect vring addresses, alignment, or memory table contents can cause kernel/user memory corruption. Endian controls are legacy-only and ignored for modern virtio 1 devices. vDPA state transitions around suspend, resume, ASID binding, and queue enablement must match device capabilities. Worker-thread controls interact with process limits, cgroups, namespaces, and lifetime management.

## Test/Build Signals

Signals include UAPI compilation, ioctl-number stability, and vhost selftests or hypervisor integration tests. Runtime coverage should configure a minimal vhost device, validate owner lifecycle, memory table setup, vring eventfd signaling, backend unbind behavior, feature-array negotiation, worker creation/attachment/freeing, and vDPA queue/config/status queries.

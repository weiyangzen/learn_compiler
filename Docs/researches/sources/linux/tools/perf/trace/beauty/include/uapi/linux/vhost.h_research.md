# Research: sources/linux/tools/perf/trace/beauty/include/uapi/linux/vhost.h

## Purpose

`vhost.h` defines the userspace ioctl ABI for in-kernel virtio accelerators used by hypervisors. It covers device ownership, feature negotiation, memory tables, logging, worker management, virtqueue setup, eventfd wiring, backend binding, and vhost-net, vhost-scsi, vhost-vsock, and vhost-vDPA device controls.

## Important APIs and Data Structures

- Generic commands include `VHOST_GET_FEATURES`, `VHOST_SET_FEATURES`, `VHOST_SET_OWNER`, `VHOST_RESET_OWNER`, `VHOST_SET_MEM_TABLE`, `VHOST_SET_LOG_BASE`, and `VHOST_SET_LOG_FD`.
- Worker controls include `VHOST_NEW_WORKER`, `VHOST_FREE_WORKER`, `VHOST_ATTACH_VRING_WORKER`, `VHOST_GET_VRING_WORKER`, and fork-owner controls.
- Virtqueue controls include `VHOST_SET_VRING_NUM`, `ADDR`, `BASE`, `GET_VRING_BASE`, endian get/set, kick/call/error eventfds, busyloop timeout get/set, backend features, and vring enable/size/group controls for vDPA.
- Backend-specific ioctls include `VHOST_NET_SET_BACKEND`, `VHOST_SCSI_SET_ENDPOINT`, `VHOST_SCSI_CLEAR_ENDPOINT`, `VHOST_SCSI_GET_ABI_VERSION`, events-missed controls, `VHOST_VSOCK_SET_GUEST_CID`, `VHOST_VSOCK_SET_RUNNING`, and many `VHOST_VDPA_*` config/status/range/group/suspend/resume queries.
- Data structures are imported from `<linux/vhost_types.h>`, such as `vhost_memory`, `vhost_vring_state`, `vhost_vring_addr`, `vhost_vring_file`, `vhost_worker_state`, `vhost_vring_worker`, `vhost_scsi_target`, `vhost_vdpa_config`, `vhost_vdpa_iova_range`, and `vhost_features_array`.

## Control Flow

The normal setup sequence starts by optionally configuring fork-owner mode, calling `VHOST_SET_OWNER`, negotiating features, installing the guest memory table, configuring each virtqueue, attaching eventfds, and binding a backend. Runtime control then updates vring base, workers, backend features, or device-specific state. Migration and vDPA flows use suspend/resume plus vring base/config queries to preserve state.

## Dependencies

The header includes `<linux/vhost_types.h>`, `<linux/types.h>`, and `<linux/ioctl.h>`. It depends on virtio feature definitions and eventfd semantics indirectly through the vhost subsystem and imported vhost type structs.

## Integration Points

Perf trace can decode vhost ioctl command numbers and associate them with the correct imported argument structs. The ABI integrates with KVM/QEMU-style hypervisors, tap/raw sockets for vhost-net, target endpoints for vhost-scsi, guest CIDs for vsock, vDPA hardware or software devices, virtqueue eventfds, memory logging, and migration tooling.

## Risks

Many ioctls are only valid after `VHOST_SET_OWNER` and for the owning process. Some settings cannot change while rings are active. Worker inheritance and fork-owner mode have cgroup, namespace, memory-space, and `RLIMIT_NPROC` implications. vDPA state save/restore requires preserving device-specific configuration and vring bases exactly, and feature arrays extend the older 64-bit feature mask.

## Test and Build Signals

Build signals include availability of all imported `vhost_types.h` structs and ioctl macros. Runtime signals include hypervisor smoke tests that negotiate features, set memory, configure queues, bind/unbind backends with `VHOST_FILE_UNBIND`, exercise eventfds, and validate vDPA suspend/resume plus feature-array ioctls on supporting kernels.

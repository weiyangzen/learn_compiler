# Research: sources/linux/drivers/vdpa/mlx5/net/mlx5_vnet.c

## Purpose
`mlx5_vnet.c` is the mlx5 vDPA network driver. It exposes mlx5 virtio-net emulation through vDPA management and device operations, creates firmware virtqueue objects, manages queue resources and RX steering, handles virtio-net control-queue commands, updates memory maps, and supports reset, suspend, resume, IRQ, notification, and vendor stats paths.

## Important APIs/data structures
The file defines queue resource structures for CQs, UMEMs, QPs, restore state, and `struct mlx5_vdpa_virtqueue`. `struct mlx5_vdpa_net` from `mlx5_vnet.h` is the primary device object. `mlx5_vdpa_ops` implements the vDPA device API: queue address/num/callback/ready/state, kicks, features, status, config, map/reset-map, ASID mapping, IRQ and notification reporting, vendor stats, reset, suspend/resume, and free. `mdev_ops` implements vDPA management `dev_add`, `dev_del`, and `dev_set_attr`.

## Control flow
The auxiliary driver probe registers one vDPA management device for an mlx5 auxiliary vnet device. `mlx5_vdpa_dev_add()` validates provisioned features, queue type, queue count, MTU, and MAC; allocates the vDPA net object; initializes async command, VQ arrays, callbacks, IRQ pool, config, shared resources, MR resources, fixed TIS/TDN resources, and a workqueue; registers the vDPA device; then pre-sets VQ resources if needed. Status transition to `DRIVER_OK` initializes the control vring, registers link notification, sets up or resumes VQs, and updates driver status. Reset unregisters link notification, tears down resources when needed, optionally cleans maps, clears callbacks/features/status, resets group-to-ASID mapping, bumps generation, and recreates default resources.

## Dependencies
The file depends on vDPA core and management APIs, vringh IOTLB helpers, virtio-net uAPI, vhost IOTLB, mlx5 core commands, CQs/QPs, vport, flow steering, MPFS MAC programming, auxiliary bus, PCI MSI-X dynamic allocation, and shared mlx5 vDPA helpers from `mlx5_vdpa.h`.

## Integration points
Firmware resource wrappers in `resources.c` create TIS/RQT/TIR, transport domain, mkeys, and async commands. Memory-region helpers in `mr.c` provide active mkeys for data queues, descriptor groups, and CVQ IOTLBs. Debugfs helpers in `debug.c` expose TIR, flow table, and optional counters. vDPA userspace drives this file through management-device creation and `vdpa_config_ops`; mlx5 core discovers it through the auxiliary driver ID `mlx5_core.vnet`.

## Risks
The file has several sensitive lifecycle boundaries: VQ resource setup/teardown under `reslock`, MR map changes while queues may be running, feature changes that require full teardown, and reset compatibility behavior. Control queue parsing trusts vringh/IOTLB plumbing and must reject invalid multiqueue commands to avoid uninitialized queue access. MAC/VLAN steering must keep MPFS state, flow table rules, hash entries, and debug counters in sync. IRQ allocation may fall back to QP event mode when dynamic MSI-X vectors are unavailable. Error unwinds in `dev_add()` rely on `.free` and `put_device()` to clean partially initialized resources.

## Test/build signals
Build signals include successful compilation with mlx5 core, vDPA, vringh, and flow steering APIs. Runtime signals include auxiliary probe and management registration, vDPA device add with required `VIRTIO_F_VERSION_1` and `VIRTIO_F_ACCESS_PLATFORM`, queue setup creating CQ/QP/UMEM/virtio objects, control queue MAC/MQ/VLAN commands returning virtio acks, map updates producing mkey changes and queue resume, link status callbacks, vendor queue stats, suspend/resume transitions, debugfs entries, and clean teardown without MR leak warnings.

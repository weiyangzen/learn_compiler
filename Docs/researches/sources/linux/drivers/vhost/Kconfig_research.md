# Research: sources/linux/drivers/vhost/Kconfig

## Purpose
This Kconfig file defines the vhost subsystem options and user-visible vhost backend drivers. It separates common infrastructure from network, SCSI, vsock, vDPA, endian, and worker-mode control options.

## Important APIs/data structures
Core symbols are `VHOST_IOTLB`, `VHOST_RING`, `VHOST_TASK`, and `VHOST`. User-visible menu entries include `VHOST_NET`, `VHOST_SCSI`, `VHOST_VSOCK`, `VHOST_VDPA`, `VHOST_CROSS_ENDIAN_LEGACY`, and `VHOST_ENABLE_FORK_OWNER_CONTROL`. `VHOST_MENU` gates display of the backend driver menu.

## Control flow
Drivers select the infrastructure they need: `VHOST_RING` selects `VHOST_IOTLB`, and `VHOST` selects both `VHOST_IOTLB` and `VHOST_TASK`. When `VHOST_MENU` is enabled, users can choose individual backend drivers, each selecting `VHOST` and declaring its own dependencies. The fork owner control option defaults to enabled and controls related ioctls and module parameter exposure.

## Dependencies
`VHOST_NET` depends on networking, eventfd, and tun/tap availability expressions. `VHOST_SCSI` depends on target core and eventfd and selects `SG_POOL`. `VHOST_VSOCK` depends on vsockets and eventfd and selects virtio-vsock common code. `VHOST_VDPA` depends on eventfd and VDPA and selects IRQ bypass manager.

## Integration points
The symbols are consumed by `drivers/vhost/Makefile` to build vhost backend modules and common objects. They also control UAPI availability for cross-endian legacy virtio and fork-owner worker behavior.

## Risks
Dependency expressions determine whether backend options are visible and buildable; incorrect dependencies can expose broken configurations. `VHOST_CROSS_ENDIAN_LEGACY` adds overhead and is only useful on limited platforms. Disabling fork-owner control removes ioctls and module parameters that userspace may expect if built against newer vhost behavior.

## Test/build signals
Build signals include the correct objects selected for each enabled backend, automatic selection of `VHOST_IOTLB` and `VHOST_TASK`, and menuconfig visibility under `VHOST_MENU`. Runtime signals include the expected vhost modules (`vhost_net`, `vhost_scsi`, `vhost_vsock`, `vhost_vdpa`) and availability of configured ioctls.

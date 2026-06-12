# Research: sources/linux/drivers/vfio/platform/vfio_amba.c

## Purpose
This file implements the deprecated AMBA bus frontend for VFIO platform common code. It binds AMBA devices to a VFIO device, exposes their single AMBA resource and IRQs, and delegates most operations to the common VFIO platform layer.

## Important APIs/data structures
`get_amba_resource()` returns `adev->res` for index 0. `get_amba_irq()` returns entries from `adev->irq[]`, translating zero to `-ENXIO` because zero means unset for AMBA. `vfio_amba_init_dev()` fills a `struct vfio_platform_device` with name, opaque AMBA pointer, AMBA flags, resource/IRQ callbacks, and `reset_required = false`. The `vfio_amba_ops` table points to common open, close, ioctl, region info, read, write, mmap, and iommufd physical operations.

## Control flow
AMBA probe logs deprecation, allocates the VFIO platform device, registers it as a group device, enables runtime PM, and stores driver data. Common init runs through the VFIO device init callback. Remove unregisters the group device, disables runtime PM, and drops the VFIO reference. Release frees common platform reset state and the generated device name.

## Dependencies
The file depends on AMBA bus infrastructure, VFIO core allocation/registration, runtime PM, and `vfio_platform_private.h`. Kconfig marks it as dependent on `ARM_AMBA || COMPILE_TEST`.

## Integration points
The AMBA driver uses the common `vfio_platform_*` operations for the user ABI and exposes the module as `vfio-amba`. It participates in iommufd through `vfio_iommufd_physical_*` callbacks. The driver table matches AMBA devices through `struct amba_id`, with binding governed by the AMBA bus and userspace driver override flow.

## Risks
The driver is deprecated and emits a deprecation warning on probe. AMBA exposes only one resource through this frontend, so devices with more complex resource layouts would need changes. Since reset is not required, devices without a working reset path can be exposed if userspace binds them.

## Test/build signals
Build requires `CONFIG_VFIO_AMBA`. Runtime signals include a deprecation message at probe, a `/dev/vfio` group or VFIO device interface for the AMBA device, correct resource and IRQ counts from VFIO ioctls, and clean runtime PM enable/disable across bind and unbind.

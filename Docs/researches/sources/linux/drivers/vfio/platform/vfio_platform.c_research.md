# Research: sources/linux/drivers/vfio/platform/vfio_platform.c

## Purpose
This file implements the generic platform bus frontend for VFIO platform devices. It translates platform resources and IRQs into the common VFIO platform device model and registers a `platform_driver` named `vfio-platform`.

## Important APIs/data structures
`get_platform_resource()` wraps `platform_get_mem_or_io()` for memory or I/O resources. `get_platform_irq()` wraps `platform_get_irq_optional()`. The `vfio_platform_ops` table delegates most device-file behavior to common VFIO platform helpers and includes iommufd physical bind/attach callbacks. `vfio_platform_init_dev()` fills `struct vfio_platform_device` fields including `opaque`, `name`, `flags = VFIO_DEVICE_FLAGS_PLATFORM`, callbacks, and `reset_required`.

## Control flow
Probe allocates a VFIO platform device for the platform device, registers it with VFIO, enables runtime PM, and stores driver data. Init copies the `reset_required` module parameter into the VFIO platform device and then runs `vfio_platform_init_common()`. Remove unregisters the VFIO group device, disables PM, and drops the VFIO reference. Release tears down common reset state.

## Dependencies
The file depends on platform bus APIs, VFIO core registration, runtime PM, and the shared VFIO platform common/IRQ implementation. It is selected by `CONFIG_VFIO_PLATFORM`.

## Integration points
The platform frontend is the standard bus binder for `vfio_platform_common.c`. It exposes resources, IRQs, reset availability, read/write/mmap, and ioctls through VFIO core. iommufd integration uses `vfio_iommufd_physical_bind`, `unbind`, `attach_ioas`, and `detach_ioas`.

## Risks
Correctness depends on platform firmware resources and IRQs being complete and in the expected order. Devices marked reset-required fail init if no compatible reset handler or ACPI reset is found. Since the driver uses generic platform resources, a wrongly bound device can expose MMIO that is unsafe to assign.

## Test/build signals
Build requires `CONFIG_VFIO_PLATFORM`. Runtime signals include successful bind to `vfio-platform`, VFIO device info reporting platform flags and correct region/IRQ counts, reset-required devices failing without a reset path, and clean open/close with runtime PM transitions.

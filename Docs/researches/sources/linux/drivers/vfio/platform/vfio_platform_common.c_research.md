# Research: sources/linux/drivers/vfio/platform/vfio_platform_common.c

## Purpose
This file provides shared VFIO platform device behavior: firmware probing, reset-handler lookup, resource enumeration, open/close sequencing, VFIO ioctls, MMIO read/write/mmap, and registration of compatible-string reset handlers.

## Important APIs/data structures
The common state is `struct vfio_platform_device` from `vfio_platform_private.h`. The file owns a global `reset_list` of `struct vfio_platform_reset_node` protected by `driver_lock`. Public helpers include `vfio_platform_init_common()`, `vfio_platform_release_common()`, `vfio_platform_open_device()`, `vfio_platform_close_device()`, `vfio_platform_ioctl()`, `vfio_platform_ioctl_get_region_info()`, `vfio_platform_read()`, `vfio_platform_write()`, `vfio_platform_mmap()`, `__vfio_platform_register_reset()`, and `vfio_platform_unregister_reset()`.

## Control flow
Initialization first probes ACPI and falls back to device-tree style `compatible` property lookup. Reset discovery uses ACPI `_RST` for ACPI devices or compatible-string lookup plus module autoload for DT-style devices. Open enumerates resources, initializes IRQs, resumes runtime PM, and calls reset; close calls reset, drops runtime PM, and cleans regions and IRQs.

The ioctl path handles `VFIO_DEVICE_GET_INFO`, `VFIO_DEVICE_GET_IRQ_INFO`, `VFIO_DEVICE_SET_IRQS`, and `VFIO_DEVICE_RESET`. Region info encodes an index into the high bits of the file offset. Read/write lazily ioremap MMIO regions and perform naturally sized 32-bit, 16-bit, or 8-bit accesses. Mmap validates shared, page-aligned requests and remaps page-aligned MMIO regions with noncached protection.

## Dependencies
The file depends on ACPI helpers, device property APIs, runtime PM, IOMMU/VFIO UAPI definitions, usercopy helpers, MMIO mapping, and the IRQ helper file for `vfio_platform_irq_init()` and `vfio_platform_set_irqs_ioctl()`.

## Integration points
Bus frontends call the init/release/open/close/ioctl/read/write/mmap helpers through their `vfio_device_ops`. Reset modules register through this file's reset list. VFIO core calls into this file through device fops. Userspace observes region offsets, IRQ metadata, reset capability, and MMIO access through the standard VFIO device ABI.

## Risks
Reset availability is central to safe assignment; optional reset can expose devices with no reliable reset function. MMIO read/write use lazy ioremap and do not implement PIO resources. Mmap only allows page-aligned regions, so firmware resource alignment directly affects userspace behavior. The reset list is module-refcounted during lookup, so unregister and module lifetime must stay synchronized.

## Test/build signals
Build requires `CONFIG_VFIO_PLATFORM_BASE`. Runtime signals include correct device info flags, expected region offsets using `VFIO_PLATFORM_INDEX_TO_OFFSET`, IRQ setup through `VFIO_DEVICE_SET_IRQS`, ACPI `_RST` or compatible reset execution on open/close/reset ioctl, and successful mmap only for page-aligned MMIO regions with matching access permissions.

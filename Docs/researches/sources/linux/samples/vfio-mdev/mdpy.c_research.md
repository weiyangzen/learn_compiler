# Research: sources/linux/samples/vfio-mdev/mdpy.c

## Purpose
`mdpy.c` is a sample VFIO mediated-device driver that exposes a synthetic PCI display device with a mmap-capable framebuffer. It demonstrates mdev parent registration, VFIO device operations, PCI config-space emulation, and `VFIO_DEVICE_QUERY_GFX_PLANE` support for simple display handoff.

## Important APIs/data structures
The central state is `struct mdev_state`, containing the embedded `vfio_device`, synthetic PCI config buffer, framebuffer allocation, selected `mdpy_type`, and operation mutex. `mdpy_types` defines the VGA, XGA, and HD model sizes and DRM format. The driver implements `vfio_device_ops`, `mdev_driver`, sysfs attributes, and mdev parent metadata.

## Control flow
Module init allocates a char-device range, registers the mdev driver, creates a parent device, and publishes three mdev types. Probe allocates a VFIO device and registers it as an emulated IOMMU device. Device init allocates config space and framebuffer memory, creates config registers, and paints a gray gradient. Read/write dispatches to config space or framebuffer offsets; mmap maps the vmalloc framebuffer; ioctl answers VFIO info, region, IRQ, reset, and graphics-plane queries.

## Dependencies
It depends on Linux VFIO, mdev, PCI constants, IOMMU emulation helpers, vmalloc mapping, DRM fourcc definitions, and local `mdpy-defs.h`.

## Integration points
Userspace VFIO consumers see PCI config region, BAR0/display regions, and gfx-plane metadata. Sysfs exposes a vendor `resolution` attribute and mdev type descriptions.

## Risks
Bounds validation is simple and returns `-EFAULT` from read/write on most access failures. BAR writes are minimal, there are no interrupts, and framebuffer writes copy from offset zero rather than using `pos`, which is acceptable for a sample but important if reused.

## Test/build signals
Built as a kernel sample module with mdev/VFIO enabled. Runtime signals are module load logs, mdev type creation under sysfs, successful VFIO region queries, mmap of BAR0, and reset repainting.

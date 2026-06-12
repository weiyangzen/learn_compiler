# Research: sources/linux/drivers/vfio/cdx/main.c

## Purpose
This file is the VFIO bus driver for CDX devices. It exposes CDX device resources and MSI interrupts through VFIO, supports reset and bus-master control, and registers devices with the VFIO group framework.

## Important APIs and Data Structures
It uses `struct vfio_cdx_device`, `struct vfio_cdx_region`, `struct vfio_device_ops vfio_cdx_ops`, and a `struct cdx_driver`. Important callbacks include open/close, ioctl, region info, mmap, reset, bind/unbind IOMMUFD, and attach/detach IOAS.

## Control Flow
Probe allocates a VFIO CDX device and registers it as a group device. Open allocates region descriptors from CDX resources, resets the device, and tries to clear bus mastering to determine BME support. Ioctls report device info, region info, IRQ info, set IRQs, reset, and process bus-master feature commands. Close frees regions, resets the device, and cleans IRQs.

## Dependencies
The implementation depends on VFIO core APIs, CDX bus resource/reset/mastering helpers, user-copy helpers, and optional CDX IRQ helpers from `intr.c`.

## Integration Points
It connects CDX devices to VFIO group and IOMMUFD physical binding callbacks. Region offsets use `vfio_cdx_index_to_offset()` from `private.h`; IRQ setup delegates to `vfio_cdx_set_irqs_ioctl()`.

## Risks
Region mmap is safe only for page-aligned resources. Bus-master feature support is conditional on `cdx_clear_master()` succeeding. IRQ paths must handle devices with zero MSI vectors and stubbed MSI support.

## Test and Build Signals
Signals include CDX driver registration, successful VFIO group registration, valid `VFIO_DEVICE_GET_INFO`, region mmap/read/write flags, reset behavior, bus-master feature ioctl results, and MSI eventfd setup when supported.

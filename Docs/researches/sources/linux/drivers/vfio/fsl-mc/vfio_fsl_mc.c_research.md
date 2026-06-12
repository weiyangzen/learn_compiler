# Research: sources/linux/drivers/vfio/fsl-mc/vfio_fsl_mc.c

## Purpose
This file implements the VFIO driver for fsl-mc bus devices, including DPRC containers and non-DPRC MC objects. It exposes MC regions, reset, command portal read/write, mmap, IRQ ioctls, and IOMMUFD physical binding.

## Important APIs and Data Structures
It uses `struct vfio_fsl_mc_device`, `struct vfio_fsl_mc_region`, `struct vfio_device_ops vfio_fsl_mc_ops`, and `struct fsl_mc_driver vfio_fsl_mc_driver`. Region offsets are encoded with `VFIO_FSL_MC_INDEX_TO_OFFSET`.

## Control Flow
Probe allocates a VFIO device, initializes DPRC or child state, registers with VFIO, scans DPRC containers when needed, and stores driver data. Open allocates region metadata. Ioctls report device/IRQ info, set IRQs through `vfio_fsl_mc_set_irqs_ioctl()`, and reset devices. Read/write map a region and transfer exactly one 64-byte MC command portal frame; write waits for command completion. Close unmaps regions, resets the device, cleans IRQs, and releases IRQ pools.

## Dependencies
Dependencies include VFIO core, fsl-mc bus/device APIs, DPRC setup/scan/reset, IOMMUFD physical callbacks, eventfd IRQ helpers, MMIO mapping, and non-atomic 64-bit IO helpers.

## Integration Points
It registers as an fsl-mc driver named `vfio-fsl-mc`, uses VFIO group device registration, and coordinates child device driver overrides through an fsl-mc bus notifier for DPRC containers.

## Risks
Portal read/write only supports 64-byte offset-zero access. DPRC regions are deliberately not mmapped. Reset failures are warned but cleanup continues. The ioctl path contains a duplicated `kfree(data)` pattern worth review for double-free risk if the exact source is compiled as shown.

## Test and Build Signals
Signals include fsl-mc probe/remove, DPRC setup and scan, VFIO info/region/IRQ ioctls, 64-byte portal read/write, mmap permission checks, reset behavior, IRQ eventfd setup, and IOMMUFD attach/detach.

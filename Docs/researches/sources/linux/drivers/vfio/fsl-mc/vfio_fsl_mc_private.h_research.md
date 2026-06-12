# Research: sources/linux/drivers/vfio/fsl-mc/vfio_fsl_mc_private.h

## Purpose
This header defines private structures and offset helpers shared by the VFIO fsl-mc core and interrupt files.

## Important APIs and Data Structures
It defines `VFIO_FSL_MC_OFFSET_SHIFT`, `VFIO_FSL_MC_OFFSET_MASK`, offset/index macros, `struct vfio_fsl_mc_irq`, `struct vfio_fsl_mc_region`, and `struct vfio_fsl_mc_device`. It declares `vfio_fsl_mc_set_irqs_ioctl()` and `vfio_fsl_mc_irqs_cleanup()`.

## Control Flow
The header has no independent control flow. It provides the region index encoding used by read/write/mmap/ioctl paths and the device state layout shared across open, IRQ, reset, and cleanup paths.

## Dependencies
Users include fsl-mc, eventfd, VFIO, resource, mutex, and notifier definitions indirectly through C files.

## Integration Points
`vfio_fsl_mc.c` uses the device and region definitions; `vfio_fsl_mc_intr.c` owns the IRQ helper implementations declared here.

## Risks
The offset encoding is part of VFIO userspace-visible behavior and must stay consistent. `ioaddr` lifetime in regions is managed by the core file, so interrupt code should not touch it.

## Test and Build Signals
Signals include successful compile of both fsl-mc source files, correct offset/index round trips, and linker resolution of the IRQ helper declarations.

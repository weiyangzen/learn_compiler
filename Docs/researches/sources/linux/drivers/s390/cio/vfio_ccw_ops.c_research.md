# Research: sources/linux/drivers/s390/cio/vfio_ccw_ops.c

## Purpose
`vfio_ccw_ops.c` implements the mediated VFIO device operations for vfio-ccw. It allocates per-device regions, exposes read/write/ioctl handlers, manages eventfd IRQ triggers, registers additional regions, handles reset and DMA invalidation, and defines the mdev driver entry points.

## Important APIs/Data Structures
Key functions are `vfio_ccw_mdev_init_dev()`, `vfio_ccw_mdev_probe()`, `vfio_ccw_mdev_open_device()`, `vfio_ccw_mdev_close_device()`, region read/write helpers, `vfio_ccw_mdev_ioctl()`, `vfio_ccw_mdev_set_irqs()`, `vfio_ccw_register_dev_region()`, `vfio_ccw_unregister_dev_regions()`, `vfio_ccw_dma_unmap()`, and `vfio_ccw_mdev_request()`. The file defines `vfio_ccw_dev_ops` and exports `vfio_ccw_mdev_driver`.

## Control Flow
Device init creates mutex/work items, allocates the channel-program staging buffer, and allocates DMA-capable usercopy region caches. Probe allocates a VFIO device and registers it as an emulated-IOMMU device. Open registers async, SCHIB, and CRW regions, then raises an OPEN FSM event. Writes to the config region copy a `ccw_io_region` from userspace and raise `IO_REQ`; ioctls report device, region, and IRQ info, set eventfds, or reset via close/open FSM cycling.

## Dependencies
The file depends on Linux VFIO/mdev APIs, nospec index hardening, eventfd, usercopy helpers, and vfio-ccw private region registration functions.

## Integration Points
It is the userspace-facing bridge to `vfio_ccw_fsm.c`, `vfio_ccw_drv.c` work handlers, and `vfio_ccw_cp.c` DMA pin tracking. `dma_unmap` resets the mdev if the invalidated IOVA overlaps pinned channel-program memory.

## Risks
Region indexing and capability reporting are ABI-sensitive. `mutex_trylock()` on write can return `-EAGAIN`, so userspace must retry. Eventfd replacement must release previous contexts. DMA invalidation must reset only when pinned pages overlap.

## Test/Build Signals
Signals include VFIO device info showing CCW and reset flags, region info for config and extra regions, IRQ eventfd setup for IO/CRW/REQ, successful config-region I/O submission, and clean open/close region registration cycles.

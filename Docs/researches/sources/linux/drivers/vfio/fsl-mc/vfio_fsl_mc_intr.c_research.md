# Research: sources/linux/drivers/vfio/fsl-mc/vfio_fsl_mc_intr.c

## Purpose
This file implements fsl-mc VFIO interrupt allocation, eventfd binding, software triggering, and cleanup.

## Important APIs and Data Structures
It operates on `struct vfio_fsl_mc_device` and `struct vfio_fsl_mc_irq`. The external entry points are `vfio_fsl_mc_set_irqs_ioctl()` and `vfio_fsl_mc_irqs_cleanup()`.

## Control Flow
IRQ setup validates trigger actions, populates the fsl-mc container IRQ pool, lazily allocates MC IRQs, and installs an eventfd-backed IRQ handler for the requested index. A negative fd disables a trigger. `DATA_NONE` and `DATA_BOOL` can software-signal configured eventfds. Cleanup disables each trigger, frees fsl-mc IRQs, and releases the IRQ array.

## Dependencies
Dependencies include fsl-mc IRQ allocation APIs, eventfd, `request_irq()`/`free_irq()`, VFIO IRQ flag semantics, and the private fsl-mc VFIO header.

## Integration Points
`vfio_fsl_mc.c` calls this file from `VFIO_DEVICE_SET_IRQS` while holding `vdev->igate`, and from close-device cleanup.

## Risks
Only one vector per IRQ index is supported (`start == 0`, `count == 1`). Allocation is lazy, so first IRQ setup can fail due to container pool or MC IRQ allocation. Eventfd replacement must release old IRQ names and contexts.

## Test and Build Signals
Signals include IRQ info count matching MC object descriptors, eventfd trigger setup and replacement, software triggering, disable with negative fd or zero-count `DATA_NONE`, and full cleanup on close.

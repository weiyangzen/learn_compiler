# Research: sources/linux/drivers/vfio/cdx/intr.c

## Purpose
This file implements MSI interrupt setup, eventfd triggering, and cleanup for VFIO CDX devices when generic MSI IRQ support is available.

## Important APIs and Data Structures
It operates on `struct vfio_cdx_device` and `struct vfio_cdx_irq` from `private.h`. Public-to-local entry points are `vfio_cdx_set_irqs_ioctl()` and `vfio_cdx_irqs_cleanup()`. Internally it uses eventfd contexts, Linux IRQ registration, MSI domain allocation, and CDX MSI enable/disable calls.

## Control Flow
`VFIO_DEVICE_SET_IRQS` reaches `vfio_cdx_set_irqs_ioctl()`, which supports trigger actions. Eventfd setup lazily enables MSI for all CDX vectors, allocates IRQs from the MSI domain, records virtual IRQ numbers, and installs per-vector handlers. Disabling with zero count and `DATA_NONE` tears down all vectors. Software-trigger commands signal existing eventfds.

## Dependencies
Dependencies include `linux/msi.h`, `linux/interrupt.h`, eventfd, CDX bus MSI helpers, and the CDX private structures.

## Integration Points
`main.c` validates the VFIO IRQ ioctl payload and calls this file. The interrupt handler simply signals the userspace eventfd, matching VFIO IRQ eventfd semantics.

## Risks
Partial vector setup must unwind cleanly. Vector bounds and `start + count` validation protect against out-of-range access. IRQ cleanup depends on holding `cdx_irqs_lock` in the caller path for state transitions.

## Test and Build Signals
Signals include successful build only with `CONFIG_GENERIC_MSI_IRQ`, `GET_IRQ_INFO` count matching CDX `num_msi`, eventfd trigger setup and replacement, software triggering via `DATA_NONE` or `DATA_BOOL`, and cleanup on close.

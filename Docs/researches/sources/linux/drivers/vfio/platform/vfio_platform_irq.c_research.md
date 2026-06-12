# Research: sources/linux/drivers/vfio/platform/vfio_platform_irq.c

## Purpose
This file implements interrupt handling for VFIO platform devices. It exposes platform IRQs to userspace through eventfds, supports mask/unmask control, and uses `vfio_virqfd` for eventfd-driven mask and unmask operations.

## Important APIs/data structures
The key structure is `struct vfio_platform_irq`, containing flags, hwirq, eventfd trigger, mask state, spinlock, and optional virqfd pointers for mask and unmask. Public functions are `vfio_platform_irq_init()`, `vfio_platform_irq_cleanup()`, and `vfio_platform_set_irqs_ioctl()`. Internal handlers include `vfio_irq_handler()` and `vfio_automasked_irq_handler()`.

## Control flow
IRQ init counts IRQs through the bus callback, allocates IRQ contexts, marks every IRQ eventfd-capable, and marks level-triggered IRQs maskable and automasked. It requests each IRQ with `IRQF_NO_AUTOEN` so delivery starts only when userspace installs a trigger eventfd. `VFIO_DEVICE_SET_IRQS` dispatches by action type: mask, unmask, or trigger. Trigger setup replaces the eventfd context and enables the IRQ; disable removes the trigger and disables the IRQ. Automasked interrupts disable themselves before signaling userspace.

## Dependencies
The file depends on Linux IRQ APIs, eventfd, spinlocks, VFIO IRQ UAPI definitions, and `vfio_virqfd_enable()/disable()` for eventfd-controlled mask/unmask callbacks.

## Integration points
`vfio_platform_common.c` calls init during device open, cleanup during close, and dispatches `VFIO_DEVICE_SET_IRQS` to `vfio_platform_set_irqs_ioctl()`. Userspace interacts through standard VFIO IRQ set actions. Level-triggered IRQ behavior is integrated with VFIO's maskable/automasked IRQ semantics.

## Risks
IRQ request failures are stored as `ERR_PTR()` in the name field and reported later from SET_IRQS for compatibility, which can surprise readers expecting init failure. Trigger replacement disables the IRQ before dropping the old eventfd. Mask state provides nested disable semantics relative to `IRQF_NO_AUTOEN`; mistakes here can cause lost interrupts or unbalanced enables. Cleanup must disable virqfds before freeing IRQs and eventfd contexts.

## Test/build signals
Build requires `CONFIG_VFIO_PLATFORM_BASE` and `VFIO_VIRQFD`. Runtime signals include `VFIO_DEVICE_GET_IRQ_INFO` reporting eventfd flags, level IRQs reporting maskable/automasked flags, `VFIO_DEVICE_SET_IRQS` accepting eventfd triggers, and eventfd signals on hardware or injected trigger actions.

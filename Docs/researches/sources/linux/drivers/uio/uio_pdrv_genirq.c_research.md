# Research: sources/linux/drivers/uio/uio_pdrv_genirq.c

## Purpose
This file provides a generic platform-device UIO driver with standard IRQ masking. It lets board files, ACPI/fwnode, or devicetree-described platform devices expose MMIO resources and an interrupt to userspace without device-specific kernel logic.

## Important APIs and Data Structures
`struct uio_pdrv_genirq_platdata` stores the selected `uio_info`, a spinlock, an IRQ-disabled bitfield, and the platform device. `uio_pdrv_genirq_handler()` disables the interrupt controller line with `disable_irq_nosync()` and records `UIO_IRQ_DISABLED`. `uio_pdrv_genirq_irqcontrol()` lets userspace enable or disable the IRQ while preserving interrupt depth. Open and release call runtime PM get/put.

## Control Flow
Probe accepts either platform data or an fwnode-generated `uio_info`. It validates that callers did not provide conflicting handlers, obtains an optional single IRQ, marks level interrupts `IRQ_DISABLE_UNLAZY`, maps platform memory resources into UIO maps, installs generic callbacks, enables runtime PM, registers cleanup with devm, and calls `devm_uio_register_device()`. The UIO core then delegates open, release, interrupt, and irqcontrol operations to this file.

## Dependencies
The driver depends on platform-device resources, UIO core, interrupt APIs, runtime PM, fwnode/device properties, and optional Open Firmware matching. `of_id` is a module parameter that can fill the single compatible entry.

## Integration Points
It registers as platform driver `uio_pdrv_genirq`. Devicetree users can supply `linux,uio-name`; legacy users can provide `struct uio_info` as platform data. Power management for the underlying device is delegated to bus/runtime PM callbacks during UIO file open and close.

## Risks
Only one IRQ is supported. Shared IRQs and preconfigured handlers are rejected. Userspace must acknowledge device interrupt causes before re-enabling the line. Runtime PM `pm_runtime_get_sync()` return values are not checked. Incorrect fwnode binding can expose device registers broadly to userspace.

## Test and Build Signals
Build coverage requires platform bus, UIO, IRQ, and runtime PM support. Runtime tests should validate no-IRQ devices, level-triggered IRQ masking, repeated userspace IRQ control without depth imbalance, runtime PM transitions on open/close, and fwnode-generated naming.

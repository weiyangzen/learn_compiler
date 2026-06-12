# Research: sources/linux/drivers/gpio/gpio-bcm-kona.c

## Purpose
This built-in platform driver supports Broadcom Kona GPIO controllers. It exposes banked GPIO lines with direction/value control, debounce configuration, GPIO power locking, and a custom IRQ domain for per-line interrupts.

## Important APIs/Data Structures
- `struct bcm_kona_gpio` stores the GPIO chip, MMIO base, IRQ domain, lock, bank count, and flexible bank array.
- `struct bcm_kona_gpio_bank` stores per-bank IRQ and back-pointer state.
- `bcm_gpio_irq_chip` implements IRQ ack, mask, unmask, type, request resources, and release resources.
- `bcm_kona_irq_ops` maps domain IRQs to GPIO offsets.

## Control Flow
`bcm_kona_gpio_probe()` counts platform IRQs to determine bank count, allocates state, creates a linear IRQ domain, maps MMIO, collects one parent IRQ per bank, resets the GPIO controller, registers the GPIO chip, installs chained handlers for each bank, and initializes locking. GPIO callbacks update per-line control and data registers. IRQ handlers scan bank status and dispatch domain IRQs.

## Dependencies
The driver depends on platform resources, OF matching, irqdomain, chained IRQ handling, gpiolib, MMIO accessors, raw spinlocks, and firmware-provided bank IRQs.

## Integration Points
It binds to `brcm,kona-gpio` and is registered with `builtin_platform_driver()`, so it is built into supported kernels rather than loaded as a normal module.

## Risks
The bank count is inferred from IRQ resources and capped at eight. IRQ domain cleanup is manual on probe failures. Lock/unlock register sequences protect hardware configuration and must be ordered correctly around direction, debounce, and IRQ changes.

## Test/Build Signals
Build signals include irqdomain and chained IRQ APIs. Runtime signals include nonzero platform IRQ count, successful IRQ domain creation, MMIO mapping, GPIO chip registration, and chained bank IRQ delivery.

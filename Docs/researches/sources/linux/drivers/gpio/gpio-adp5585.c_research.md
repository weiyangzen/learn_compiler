# Research: sources/linux/drivers/gpio/gpio-adp5585.c

## Purpose
This driver exposes GPIOs and optional GPIO interrupts for ADP5585 and ADP5589 keypad/GPIO MFD devices. It supports direction control, value access, bias, drive mode, debounce, request/free pin ownership, and IRQ event translation.

## Important APIs/Data Structures
- `struct adp5585_gpio_chip` describes per-variant register layout, bank calculation, bit calculation, and feature holes.
- `struct adp5585_gpio_dev` holds the `gpio_chip`, regmap, variant info, IRQ masks, notifier block, and bus lock.
- `adp5585_irq_chip` implements mask/unmask/type and bus lock callbacks.

## Control Flow
`adp5585_gpio_probe()` obtains the parent MFD state, selects variant info from the platform ID, mirrors the parent firmware node, initializes GPIO callbacks, optionally registers a notifier-backed interrupt controller, initializes locking, and registers the chip. GPIO operations translate offsets into variant-specific register banks and bits. IRQ events arrive from the parent event notifier and are dispatched to mapped GPIO IRQs.

## Dependencies
The file depends on the ADP5585 MFD core, regmap, gpiolib, notifier chains, mutexes, platform IDs, and IRQ support.

## Integration Points
It is built by `CONFIG_GPIO_ADP5585` and binds to `adp5585-gpio` or `adp5589-gpio` platform devices created by the MFD parent.

## Risks
Variant-specific register maps are easy to misalign, especially around the ADP5585 bias hole. IRQ handling depends on parent event delivery, not a direct hardware IRQ in this child. Request/free must preserve keypad-vs-GPIO pin ownership.

## Test/Build Signals
Build checks include MFD register definitions and IRQ chip callbacks. Runtime signals include successful parent regmap lookup, optional interrupt-controller validation, notifier registration, and GPIO chip registration with `adp5585->n_pins` lines.

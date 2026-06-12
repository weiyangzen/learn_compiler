# Research: sources/linux/drivers/gpio/gpio-zevio.c

## Purpose

This file implements the GPIO controller for LSI ZEVIO SoCs. It exposes up to 32 MMIO GPIO lines arranged in four eight-pin sections, with direction, output, input, and interrupt-mask registers. The IRQ hook is intentionally unimplemented.

## Important APIs/Data Structures

`struct zevio_gpio` stores the gpio chip, MMIO base, and spinlock. Register constants describe section size and per-section offsets for interrupt status/mask, direction, output, input, and sticky interrupts. Helpers `zevio_gpio_port_get` and `zevio_gpio_port_set` calculate the section offset. GPIO callbacks are get, set, direction input, direction output, and `zevio_gpio_to_irq`.

## Control Flow

Probe allocates state, copies `zevio_gpio_chip`, maps the MMIO resource, reads the `ngpios` property, registers the chip with `devm_gpiochip_add_data`, and masks interrupts for all four sections. Get chooses input or output register depending on current direction. Set and direction changes perform read-modify-write sequences under the spinlock.

## Dependencies

The driver depends on platform devices, OF matching, device properties, MMIO accessors, gpiolib, spinlocks, and built-in platform driver registration.

## Integration Points

It matches `"lsi,zevio-gpio"`. GPIO consumers use the registered chip with dynamic base. `to_irq` currently returns `-ENXIO`, so interrupt consumers cannot use this controller through gpiolib yet.

## Risks

IRQ registers exist but IRQ support is marked TODO, so consumers expecting GPIO interrupts will fail. The driver depends on a valid `ngpios` firmware property. Direction and output are separate read-modify-write operations and rely on the spinlock. Section math assumes eight pins per section.

## Test/Build Signals

Build signals include the OF match table and `builtin_platform_driver(zevio_gpio_driver)`. Runtime checks should cover MMIO mapping, `ngpios` property handling, get/set/direction behavior across section boundaries, interrupt masking during probe, and `to_irq` returning `-ENXIO`.

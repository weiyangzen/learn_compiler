# Research: sources/linux/drivers/gpio/gpio-altera.c

## Purpose
This driver supports Altera PIO soft IP blocks as memory-mapped GPIO controllers, with optional interrupt-controller behavior for edge or level-high interrupts.

## Important APIs/Data Structures
- `struct altera_gpio_chip` stores the embedded `gpio_chip`, MMIO base, raw spinlock, interrupt type, mapped IRQ, and line count.
- Register macros define data, direction, interrupt mask, and edge-capture offsets.
- `altera_gpio_irq_chip` supplies mask/unmask, type programming, and startup callbacks.

## Control Flow
`altera_gpio_probe()` reads `altr,ngpio` and optional `altr,interrupt-type`, maps registers, initializes callbacks and IRQ chip metadata, and registers the GPIO chip. Data and direction callbacks use locked read-modify-write sequences. Chained handlers scan pending bits and dispatch nested GPIO IRQs.

## Dependencies
The driver depends on platform resources, OF/property data, gpiolib, IRQ domains provided by gpiochip IRQ integration, raw spinlocks, and MMIO accessors.

## Integration Points
It is selected by `CONFIG_GPIO_ALTERA`, binds to `altr,pio-1.0`, and registers through explicit module init/exit functions around `platform_driver_register()`.

## Risks
The interrupt mode is a hardware synthesis-time property; programming the wrong handler for edge versus level-high mode can lose or storm interrupts. Line count is capped at 32 and must match the synthesized PIO width.

## Test/Build Signals
Build coverage checks platform and IRQ chip APIs. Runtime signals include valid `altr,ngpio`, mapped MMIO resource, optional parent IRQ setup, and GPIO/IRQ operation through gpiolib.

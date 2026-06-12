# Research: sources/linux/drivers/gpio/gpio-blzp1600.c

## Purpose
This platform driver supports the Blaize BLZP1600 GPIO controller. It uses generic MMIO GPIO support for value/direction operations and adds interrupt and debounce configuration.

## Important APIs/Data Structures
- `struct blzp1600_gpio` stores the generic GPIO chip, MMIO base, and parent IRQ.
- Register macros define direction, data set/clear, interrupt enable/status/mask/type, clear, debounce, and filter registers.
- `blzp1600_gpio_irqchip` implements IRQ mask, unmask, ack, enable, disable, and type programming.

## Control Flow
`blzp1600_gpio_probe()` maps MMIO, initializes the generic GPIO chip with input, set, clear, and direction registers, installs `set_config()` for debounce, optionally configures a parent IRQ when firmware declares `interrupt-controller`, and registers the GPIO chip. IRQ handling reads masked interrupt status, dispatches child IRQs, and acknowledges lines.

## Dependencies
The driver depends on platform devices, OF/property data, gpiolib generic MMIO helpers, interrupt support, MMIO accessors, and spinlock-safe read-modify-write helpers.

## Integration Points
It is built by `CONFIG_GPIO_BLZP1600`, binds to `blaize,blzp1600-gpio`, and exposes optional IRQ functionality through `gpio_irq_chip`.

## Risks
Interrupt type programming manipulates several related registers, so missed masking can produce wrong edge/level behavior. Debounce configuration is hardware-specific and limited to supported config parameters. Optional IRQ setup must be gated on firmware declaration.

## Test/Build Signals
Build signals include generic GPIO and IRQ chip APIs. Runtime success requires MMIO mapping, GPIO registration, and, when enabled, parent IRQ acquisition and child interrupt delivery.

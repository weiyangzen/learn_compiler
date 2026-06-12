# Research: sources/linux/drivers/gpio/gpio-amdpt.c

## Purpose
This platform driver exposes AMD Promontory GPIO registers through the generic MMIO GPIO helper. It supports either 8 or 24 GPIOs depending on ACPI match data.

## Important APIs/Data Structures
- `struct pt_gpio_chip` embeds a `gpio_generic_chip` and stores the mapped register base.
- Register macros identify direction, input data, output data, clock rate, and sync registers.
- ACPI IDs `AMDIF030` and `AMDIF031` provide the GPIO count through driver data.

## Control Flow
`pt_gpio_probe()` maps the platform MMIO resource, initializes a generic GPIO chip with input/output/direction registers, sets request/free callbacks that manipulate clock/sync state, and registers the chip with gpiolib.

## Dependencies
The driver depends on ACPI platform matching, gpiolib generic MMIO helpers, platform MMIO resources, and spinlock-capable generic GPIO operations.

## Integration Points
It is built by `CONFIG_GPIO_AMDPT` and registered with `module_platform_driver()`. ACPI firmware supplies the device and determines line count.

## Risks
Request/free side effects on clock/sync registers are hardware-specific and can affect line availability. Incorrect ACPI match data would expose the wrong number of GPIOs. Generic MMIO configuration assumes the hardware register layout exactly matches the helper model.

## Test/Build Signals
Build signals cover ACPI and `gpio_generic_chip_init()`. Runtime success requires an ACPI match, MMIO resource mapping, and a GPIO chip with either 8 or 24 lines.

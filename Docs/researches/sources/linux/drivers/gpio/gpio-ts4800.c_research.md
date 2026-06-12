# Research: sources/linux/drivers/gpio/gpio-ts4800.c

## Purpose
This compact platform driver exposes the Technologic Systems TS-4800 FPGA GPIO block using the generic MMIO GPIO helper.

## Important APIs/Data Structures
There is no private data structure beyond `struct gpio_generic_chip`. Probe builds a `struct gpio_generic_chip_config` with 16-bit register width and input, output, and direction register offsets.

## Control Flow
`ts4800_gpio_probe()` allocates a generic chip, maps the MMIO resource, initializes the generic GPIO chip with `dat`, `set`, and `dirout` register pointers, and registers it with devm gpiolib. The generic helper supplies the concrete get/set/direction callbacks.

## Dependencies
It depends on platform devices, OF matching, MMIO resources, `CONFIG_GPIO_GENERIC`, and gpiolib.

## Integration Points
It binds to `technologic,ts4800-gpio`. The driver uses `module_platform_driver_probe()`, so probe-only behavior is expected and remove is not implemented.

## Risks
All behavioral correctness is delegated to the generic helper and the register layout. No explicit `ngpio` is set locally, so the helper/defaults and platform description must be correct. There is no interrupt support.

## Test/Build Signals
Build requires `linux/gpio/generic.h`. Runtime validation should check MMIO resource size, 16-bit access behavior, input register reads, output register writes, and direction register semantics.

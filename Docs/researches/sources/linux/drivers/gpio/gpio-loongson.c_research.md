# Research: sources/linux/drivers/gpio/gpio-loongson.c

## Purpose
This legacy driver exposes GPIOs on Loongson-2F/3A/3B systems through fixed Loongson register macros. It supports a small fixed-base gpiochip and registers its own platform device during early boot.

## Important APIs/Data Structures
The driver uses global `gpio_lock` and Loongson macros `LOONGSON_GPIODATA` and `LOONGSON_GPIOIE`. Constants define 4 GPIOs for non-64-bit Loongson and 16 GPIOs for `CONFIG_CPU_LOONGSON64`. GPIO callbacks implement get, set, direction input, and direction output.

## Control Flow
`postcore_initcall` registers a platform driver and a simple `loongson-gpio` platform device. Probe allocates a gpiochip, assigns fixed base 0 and the configured GPIO count, installs callbacks, and registers it. Get reads input bits at an offset of 16 from the data register; set writes output bits in the low half.

## Dependencies
It depends on Loongson architecture headers, platform device registration, spinlocks, direct macro-based register access, and gpiolib.

## Integration Points
The driver is self-instantiating rather than firmware matched. It provides the old `loongson-gpio` platform name, which overlaps with newer Loongson naming but uses architecture-specific fixed registers.

## Risks
`gpiochip_add_data` is not devm-managed despite devm allocation of the chip, and there is no remove path. Fixed base 0 can conflict with other legacy gpiochips. The register contract is architecture-specific and unsuitable for newer data-driven Loongson GPIO blocks.

## Test/Build Signals
Build signals require Loongson architecture macros. Runtime checks should verify postcore registration, fixed GPIO count per CPU config, input bit offset handling, direction bit polarity in `LOONGSON_GPIOIE`, and absence of base conflicts.

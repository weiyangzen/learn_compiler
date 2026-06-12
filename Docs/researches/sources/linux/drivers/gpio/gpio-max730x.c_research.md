# Research: sources/linux/drivers/gpio/gpio-max730x.c

## Purpose
This file implements shared GPIO behavior for Maxim MAX7300/MAX7301 expanders. Bus-specific wrappers supply read/write functions, while this core handles GPIO direction, values, pull-up configuration, initialization, and power-down.

## Important APIs/Data Structures
The shared `struct max7301` contains a gpiochip, lock, register caches, output-level cache, optional platform data, and bus callbacks. Important functions include `max7301_direction_input`, `max7301_direction_output`, `max7301_get`, `max7301_set`, `__max730x_probe`, and `__max730x_remove`.

## Control Flow
Shared probe initializes the lock, powers up the chip, applies platform-data base and pull-up bitmap, installs gpiochip callbacks, initializes cached port configuration registers to input without pull-up disabled (`0xAA`), programs each pin as input, and registers the gpiochip. Direction output writes the value first, then updates the port configuration bits; direction input updates the pin configuration to input with or without pull-up.

## Dependencies
It depends on gpiolib, mutexes, platform data from `linux/spi/max7301.h`, and caller-provided bus callbacks. It exports `__max730x_probe` and `__max730x_remove` for I2C/SPI wrappers.

## Integration Points
`gpio-max7300.c` and `gpio-max7301.c` are direct consumers. The core hides the unused first four physical pins by adding four to logical offsets, exposing 28 GPIOs.

## Risks
The output level is cached for output reads, so external state changes are not visible for outputs. Datasheet constraints require avoiding invalid zero configuration writes; initialization carefully seeds caches with `0xAA`. Platform data is the only source for legacy fixed base and input pull-up bitmap.

## Test/Build Signals
Build signals are exported shared symbols and wrapper linkage. Runtime tests should cover logical-to-physical offset adjustment, all direction transitions, pull-up platform data, output cache reads, initialization writes for all ports, and remove-time chip power-down.

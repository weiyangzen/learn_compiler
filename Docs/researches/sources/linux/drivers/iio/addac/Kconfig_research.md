# Research: sources/linux/drivers/iio/addac/Kconfig

## Purpose

This Kconfig file defines the build-time menu and configuration symbols for IIO devices that combine ADC and DAC functionality.

## Important APIs/Data Structures

- `config AD74115` enables the Analog Devices AD74115H single-channel software configurable I/O driver.
- `config AD74413R` enables the Analog Devices AD74412R/AD74413R quad-channel software configurable I/O driver.
- `config STX104` enables the Apex Embedded Systems STX104 PC/104 mixed-signal board driver.
- The menu is named `Analog to digital and digital to analog converters`.

## Control Flow

Kconfig has declarative control flow. Selecting each symbol controls whether its corresponding object is built by the ADDAC Makefile. Dependency and `select` statements pull in required infrastructure such as SPI, GPIOLIB, REGMAP_SPI, IIO buffers, triggered buffers, ISA bus support, GPIO_REGMAP, and I8254.

## Dependencies

AD74115 and AD74413R require `GPIOLIB && SPI`, select `CRC8`, `REGMAP_SPI`, `IIO_BUFFER`, and `IIO_TRIGGERED_BUFFER`. STX104 requires `PC104 && X86` and selects ISA, regmap-mmio, GPIO, GPIO regmap, and I8254 support.

## Integration Points

The symbols map directly to `obj-$(CONFIG_...)` entries in `drivers/iio/addac/Makefile`. Help text documents module names: `ad74115`, `ad74413r`, and STX104 base-address configuration through the `base` module parameter.

## Risks

Missing dependency selections would produce compile or link failures only for affected configurations. The comment requires alphabetical ordering, so new entries should maintain menu and Makefile consistency. Selecting broad subsystems can enlarge minimal kernel builds.

## Test/Build Signals

Build signals are `CONFIG_AD74115=m/y`, `CONFIG_AD74413R=m/y`, or `CONFIG_STX104=m/y` producing the expected objects and satisfying dependencies during `olddefconfig` and kernel/module compilation.

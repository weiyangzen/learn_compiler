# Research: sources/linux/drivers/iio/light/st_uvis25.h

## Purpose
This header defines the shared interface for the STMicroelectronics UVIS25 UV sensor driver. It lets the bus-specific I2C and SPI front ends share the same core probe and power-management implementation.

## Important APIs/data structures
`ST_UVIS25_DEV_NAME` defines the common device name `uvis25`. `struct st_uvis25_hw` is the core per-device state: it stores the shared regmap, optional IIO trigger, enabled flag, and bus-provided IRQ number. The header declares `st_uvis25_probe()` for bus drivers and exports `st_uvis25_pm_ops` for attaching the same suspend/resume behavior to I2C and SPI drivers.

## Control flow
Bus drivers create an appropriate regmap, then call `st_uvis25_probe(dev, irq, regmap)`. The core owns IIO allocation, WHOAMI validation, sensor initialization, optional trigger/buffer allocation, and IIO registration. The PM ops declared here are implemented in the core and referenced by both bus drivers.

## Dependencies
The header includes IIO core declarations and relies on externally visible `struct regmap`, `struct device`, and `struct dev_pm_ops` declarations from including translation units. It is tightly coupled to `st_uvis25_core.c`, `st_uvis25_i2c.c`, and `st_uvis25_spi.c`.

## Integration points
Its main integration point is the namespace-exported core probe function consumed by the I2C and SPI modules. The single hardware state structure is the ABI between front ends and core logic.

## Risks
Any change to `struct st_uvis25_hw` affects both bus front ends and the core. The header intentionally exposes only a narrow API; adding bus-specific assumptions here would make the split driver harder to maintain.

## Test/build signals
Build signals are indirect: the header must compile when included by all three UVIS25 source files, and the declarations must match the namespace exports/imports used by the core, I2C, and SPI modules.

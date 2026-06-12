# Research: sources/linux/drivers/mfd/wm831x-spi.c

## Purpose
This file is the SPI bus front end for WM831x/WM832x PMICs. It mirrors the I2C wrapper but initializes an SPI regmap and registers an SPI driver for systems where the PMIC control interface is SPI.

## Important APIs/data structures
`wm831x_spi_probe()` is the main probe routine. `wm831x_spi_ids[]` maps SPI modaliases to `enum wm831x_parent` values for WM8310, WM8311, WM8312, WM8320, WM8321, WM8325, and WM8326. `wm831x_spi_pm` wires freeze/suspend and poweroff callbacks to core helpers. `wm831x_spi_driver` uses name `"wm831x"`, the shared OF match table, ID table, and probe callback. `wm831x_spi_init()` registers the SPI driver at subsystem init time.

## Control flow
Probe obtains device match data, allocates and stores `struct wm831x`, forces `spi->mode = SPI_MODE_0`, records device and variant, initializes `wm831x->regmap` with `devm_regmap_init_spi()` and `wm831x_regmap_config`, copies platform data when present, and delegates to `wm831x_device_init(wm831x, spi->irq)`. Suspend/freeze calls `wm831x_device_suspend()`. Poweroff calls `wm831x_device_shutdown()`.

## Dependencies
The file depends on Linux SPI, OF matching, PM ops, regmap, devres allocation, and WM831x core definitions. It depends directly on core exports for register-map configuration, OF matching, initialization, suspend, and shutdown.

## Integration points
The SPI wrapper is selected through SPI board data, modalias tables, or compatible strings. It passes the parent IRQ to the shared interrupt controller and passes platform data to the shared core. All child device creation occurs after common core initialization, keeping regulator/RTC/GPIO/power integration independent of bus type.

## Risks
`wm831x_spi_init()` logs registration failure but returns zero unconditionally, which can hide SPI driver registration failure from initcall status. Probe sets `spi->mode` but does not call a visible SPI setup helper in this file, so correctness depends on SPI core behavior around mode assignment before regmap I/O. Like the I2C wrapper, it has no remove path and is oriented toward non-hotplug PMICs.

## Test/build signals
Build coverage requires SPI, regmap SPI support, and WM831x core. Runtime signals include successful SPI driver registration, successful match data lookup, regmap allocation, correct revision logging from the core, and working child devices over SPI. Suspend/freeze and poweroff should be exercised on an SPI-connected board.

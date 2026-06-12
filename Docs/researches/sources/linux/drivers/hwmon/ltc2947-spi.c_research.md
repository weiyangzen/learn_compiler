# Research: sources/linux/drivers/hwmon/ltc2947-spi.c

## Purpose
This file binds the LTC2947 core driver to SPI. It supplies the SPI-specific regmap format and delegates the sensor setup and hwmon interface to `ltc2947-core.c`.

## Important APIs/Data Structures
The SPI `regmap_config` uses 16-bit register addresses, 8-bit values, and `read_flag_mask = BIT(0)`. `ltc2947_probe()` creates the map with `devm_regmap_init_spi()` and calls `ltc2947_core_probe(map, spi_get_device_id(spi)->name)`. The SPI ID table and `spi_driver` describe module binding.

## Control Flow
On probe, the wrapper initializes a regmap from the SPI device. If successful, it forwards the map and chip name to the core. The driver struct wires in shared OF matching and PM operations exported by the core, then `module_spi_driver()` handles registration.

## Dependencies
The file depends on SPI, regmap, module support, OF declarations, and the shared `ltc2947.h` interface.

## Integration Points
It integrates with the core via `ltc2947_core_probe`, `ltc2947_of_match`, and `ltc2947_pm_ops`. It binds to the `"ltc2947"` SPI device ID, and the hwmon name comes from the SPI device ID entry.

## Risks
The SPI regmap addressing differs from I2C: register addresses are 16 bits and reads depend on the flag mask. A mismatch between this regmap format and the core's register constants would make all core accesses fail. The probe path assumes a valid SPI device ID is available.

## Test/Build Signals
Compile checks should catch missing exported core symbols. Runtime checks should verify SPI probe, regmap read/write behavior, shared hwmon attributes, and suspend/resume via the inherited PM ops.

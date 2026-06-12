# Research: sources/linux/drivers/iio/gyro/bmg160_i2c.c

## Purpose
This file provides the I2C transport wrapper for the shared BMG160/BMI055/BMI088 gyroscope core.

## Important APIs/Data Structures
- `bmg160_regmap_i2c_conf` defines 8-bit registers, 8-bit values, and max register `0x3f`.
- `bmg160_i2c_probe()` creates the I2C regmap and calls `bmg160_core_probe()`.
- `bmg160_i2c_remove()` delegates teardown to `bmg160_core_remove()`.
- I2C, OF, and ACPI match tables enumerate supported device names.

## Control Flow
Probe initializes a devm I2C regmap, chooses the IIO name from I2C ID data or ACPI name, and passes the parent device, regmap, IRQ, and name to the common core. Remove calls the core remove function.

## Dependencies
The wrapper depends on I2C, regmap I2C, IIO naming helpers, module/device-table support, and the local `bmg160.h` core interface.

## Integration Points
Kconfig `BMG160_I2C` selects `REGMAP_I2C`; `BMG160` selects this wrapper when I2C is available. The driver matches `bosch,bmg160`, `bosch,bmi055_gyro`, `bosch,bmi088_gyro`, and ACPI `BMG0160`.

## Risks
The wrapper has little local logic, so most failures are regmap allocation, missing match/name data, or IRQ/property issues passed into the core. ACPI naming must produce a valid IIO device name when no I2C ID is available.

## Test/Build Signals
Build with `CONFIG_BMG160_I2C` and `REGMAP_I2C`. Runtime signals are successful regmap creation, core probe success, and clean remove with no unresolved exported core symbols.

# Research: sources/linux/drivers/iio/gyro/fxas21002c_spi.c

## Purpose
This file provides the SPI transport wrapper for the shared FXAS21002C gyroscope core.

## Important APIs/Data Structures
- `fxas21002c_regmap_spi_conf` defines 8-bit registers, 8-bit values, and max register `FXAS21002C_REG_CTRL3`.
- `fxas21002c_spi_probe()` initializes the SPI regmap and delegates common setup to `fxas21002c_core_probe()`.
- `fxas21002c_spi_remove()` delegates teardown.
- SPI and OF match tables advertise `"fxas21002c"` and `"nxp,fxas21002c"`.

## Control Flow
Probe retrieves the SPI ID, initializes a devm SPI regmap, and passes the device, regmap, IRQ, and ID name into the shared core. Remove invokes the core remove function.

## Dependencies
The wrapper depends on SPI, regmap SPI, module/device matching, and the namespaced exported core interface.

## Integration Points
Kconfig `FXAS21002C_SPI` selects `REGMAP_SPI`. The wrapper shares `fxas21002c_pm_ops` and imports namespace `IIO_FXAS21002C`.

## Risks
The wrapper assumes SPI ID data is available for naming. Register access is generic regmap SPI, so any device-specific SPI read/write convention would need to be reflected in the regmap configuration.

## Test/Build Signals
Build with `CONFIG_FXAS21002C_SPI` and namespace import validation. Runtime signals include successful SPI regmap creation, core probe success, IRQ propagation, and clean remove.

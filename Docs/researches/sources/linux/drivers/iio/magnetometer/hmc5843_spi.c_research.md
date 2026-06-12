# Research: sources/linux/drivers/iio/magnetometer/hmc5843_spi.c

## Purpose
This file is the SPI transport wrapper for the HMC5983 member of the HMC5843-family core driver. It configures SPI, defines SPI regmap access policy, and delegates IIO behavior to `hmc5843_core.c`.

## Important APIs/Data Structures
The wrapper defines the same readable, writable, and volatile register ranges as the I2C wrapper, but adds SPI `read_flag_mask = 0xc0` for autoincrement reads. `hmc5843_spi_probe()` forces SPI mode 3, limits speed to 8 MHz, initializes regmap, and calls `hmc5843_common_probe()` with `HMC5983_ID`.

## Control Flow
Probe configures the SPI device, initializes regmap, then enters the common probe. Remove calls the common remove helper. The SPI ID table only contains `hmc5983`.

## Dependencies
It depends on SPI, regmap-SPI, IIO types, the shared HMC header/core, and namespace `IIO_HMC5843`. PM uses `hmc5843_pm_ops` from the common core.

## Integration Points
It registers an SPI driver named `hmc5843` for modalias `hmc5983`. Kconfig builds it via `CONFIG_SENSORS_HMC5843_SPI`, which selects the common core and `REGMAP_SPI`.

## Risks
Only SPI ID matching is present; there is no OF table in this file. Forcing SPI mode/speed in probe can override board-provided defaults, which is correct for the device but should be verified on controllers with constraints. The read flag mask must match HMC5983 SPI framing or bulk reads will be corrupt.

## Test/Build Signals
Build with `SENSORS_HMC5843_SPI=m` and ensure namespace imports resolve. Runtime tests should verify SPI setup, ID validation through the core, direct and buffered reads, PM sleep/resume, and operation at the configured maximum speed.

# Research: sources/linux/drivers/iio/gyro/bmg160_spi.c

## Purpose
This file provides the SPI transport wrapper for the shared BMG160/BMI055/BMI088 gyroscope core.

## Important APIs/Data Structures
- `bmg160_regmap_spi_conf` defines 8-bit registers, 8-bit values, and max register `0x3f`.
- `bmg160_spi_probe()` creates the SPI regmap and delegates to `bmg160_core_probe()`.
- `bmg160_spi_remove()` delegates to `bmg160_core_remove()`.
- SPI and OF match tables advertise BMG160, BMI055 gyro, and BMI088 gyro compatibility.

## Control Flow
Probe retrieves the SPI ID, initializes a devm SPI regmap, and passes the device, regmap, IRQ, and ID name to the shared core. Remove invokes common teardown.

## Dependencies
The wrapper depends on SPI, regmap SPI, module support, and the local `bmg160.h` exported core interface.

## Integration Points
Kconfig `BMG160_SPI` selects `REGMAP_SPI`; `BMG160` selects this wrapper when SPI is available. The wrapper shares `bmg160_pm_ops` with the I2C wrapper and uses the same core channel/event/buffer implementation.

## Risks
The SPI wrapper assumes `spi_get_device_id()` succeeds for naming. Transport-specific regmap setup must remain aligned with the chip's 8-bit register protocol.

## Test/Build Signals
Build with `CONFIG_BMG160_SPI` and `REGMAP_SPI`. Runtime signals include successful SPI regmap creation, core probe success, correct OF/SPI matching, and clean remove via common core cleanup.

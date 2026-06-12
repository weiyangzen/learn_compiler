# Research: sources/linux/drivers/iio/gyro/adxrs450.c

## Purpose
This file implements an SPI IIO direct-mode driver for ADXRS450 and ADXRS453 digital gyroscopes.

## Important APIs/Data Structures
- `struct adxrs450_state` stores the SPI device, transfer mutex, and aligned 32-bit TX/RX words.
- `adxrs450_spi_read_reg_16()`, `adxrs450_spi_write_reg_16()`, and `adxrs450_spi_sensor_data()` implement the device command protocol and parity bit generation.
- `adxrs450_initial_setup()` performs the startup sequence and fault-register validation.
- `adxrs450_channels[][]` selects channel capabilities by chip ID.

## Control Flow
Probe allocates and registers the IIO device, then runs the recommended startup sequence. Runtime raw reads either request sensor data or read temperature/fault-related registers. Calibration bias writes program the dynamic null correction register for ADXRS450 when exposed.

## Dependencies
The driver depends on SPI, IIO core, mutexes, delay helpers, and bit-count helpers. Device matching is by SPI IDs `"adxrs450"` and `"adxrs453"`.

## Integration Points
Kconfig `ADXRS450` builds `adxrs450.o`. IIO exposes angular velocity, temperature, scale, quadrature correction, and chip-dependent calibration bias attributes.

## Risks
The initial setup checks specific status patterns and fault bits; boards with unusual reset sequencing may fail probe. Command parity must be correct for register transactions. The driver registers the IIO device before setup, so probe failure after registration depends on devm cleanup.

## Test/Build Signals
Build with `CONFIG_ADXRS450` and SPI enabled. Runtime signals include expected startup responses, empty low fault bits, readable angular velocity/temperature, and accepted calibration-bias writes within `[-0x400, 0x400)`.

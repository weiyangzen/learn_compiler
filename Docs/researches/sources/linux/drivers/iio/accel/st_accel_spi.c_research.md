# Research: sources/linux/drivers/iio/accel/st_accel_spi.c

## Purpose

This file is the SPI bus front end for the ST accelerometer common driver. It maps SPI IDs and OF compatibles to common accelerometer device names, configures ST SPI register access, enables power, and delegates the rest of probe to the common accelerometer core.

## Important APIs/Data Structures

- `st_accel_of_match` maps device-tree compatibles to the canonical names defined in `st_accel.h`.
- `st_accel_id_table` exposes SPI modalias IDs for supported devices.
- `st_accel_spi_probe()` performs name normalization, settings lookup, IIO allocation, SPI configuration, power enable, and common probe delegation.
- `st_accel_driver` registers the Linux `spi_driver`.

## Control Flow

- Probe calls `st_sensors_dev_name_probe()` using `spi->modalias`, then retrieves common settings with `st_accel_get_settings()`.
- It allocates an IIO device with private `struct st_sensor_data`, stores the settings pointer, and calls `st_sensors_spi_configure()`.
- After power is enabled with `st_sensors_power_enable()`, the shared `st_accel_common_probe()` path verifies the chip and registers the IIO device.

## Dependencies

- Linux SPI, module, mod_devicetable, and IIO APIs.
- ST common SPI helper APIs from `linux/iio/common/st_sensors_spi.h`.
- Shared accelerometer names and buffer declarations from `st_accel.h`.

## Integration Points

- Device tree compatibles and SPI IDs are the bus-level entry points for the common ST accelerometer driver.
- The SPI front end imports namespace `IIO_ST_SENSORS` for settings and common probe functions.
- Common core behavior after probe includes raw/scale/frequency attributes, mount matrix, debugfs register access, and optional triggered buffers.

## Risks

- Device-name consistency is critical across OF match data, SPI modalias IDs, and the common settings table.
- Some OF compatibles preserve older naming conventions, so removing aliases can break existing device trees.
- SPI configuration and power enable happen before common probe; failures rely on devm resource cleanup and common helper behavior.
- New devices must be checked for SPI-specific constraints such as multi-read support and SIM bits in the shared settings.

## Test/Build Signals

- Build signal: `module_spi_driver(st_accel_driver)` and SPI/OF device tables compile with ST common SPI support.
- Probe signal: settings lookup, SPI bus configuration, power enable, ID verification in common probe, and IIO registration succeed.
- Runtime signal: direct reads and triggered buffers behave identically to the common core but over SPI transport.

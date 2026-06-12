# Research: sources/linux/drivers/iio/gyro/st_gyro_core.c

## Purpose
This file implements the shared core for multiple STMicroelectronics three-axis gyroscopes, describing device variants, full-scale settings, output data registers, common IIO attributes, and shared probe logic.

## Important APIs/Data Structures
- `st_gyro_sensors_settings[]` maps supported device names to `st_sensor_settings` entries with WHOAMI values, ODR tables, power registers, data-ready configuration, full-scale tables, and multi-read behavior.
- `st_gyro_16bit_channels[]` defines X/Y/Z angular velocity channels with mount-matrix ext info.
- `st_gyro_read_raw()` and `st_gyro_write_raw()` delegate raw, scale, and sample-frequency operations to ST common helpers.
- `st_gyro_get_settings()` and `st_gyro_common_probe()` are exported in namespace `IIO_ST_SENSORS`.

## Control Flow
Bus wrappers allocate an IIO device and attach transfer functions, then call `st_gyro_common_probe()`. The core initializes common channel and platform data, verifies device settings, powers on/configures the sensor through ST common helpers, allocates optional ring support, configures triggers, and registers the IIO device.

## Dependencies
The core depends on IIO core, optional buffer support, the ST sensors common framework, and local `st_gyro.h` definitions. It imports/exports namespace `IIO_ST_SENSORS`.

## Integration Points
`st_gyro_i2c.c` and `st_gyro_spi.c` provide transport-specific transfer functions and matching. User space sees ST gyro IIO channels, sample-frequency and scale availability, raw reads, mount matrix, and optional triggered buffers.

## Risks
The large device-settings table must stay consistent with supported IDs and bus match tables. Device variant differences in ODR/full-scale/register layout are table-driven, so table errors propagate to all transport wrappers. Optional buffer behavior must be correct when `CONFIG_IIO_BUFFER` is disabled.

## Test/Build Signals
Build with `CONFIG_IIO_ST_GYRO_3AXIS`, I2C and/or SPI wrappers, and buffer enabled/disabled. Runtime signals include WHOAMI validation, successful common probe, correct scale/ODR availability for each variant, raw axis reads, and optional trigger/buffer capture.

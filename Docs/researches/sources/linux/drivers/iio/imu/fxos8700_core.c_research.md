# Research: sources/linux/drivers/iio/imu/fxos8700_core.c

## Purpose
This file is the shared IIO core for the NXP FXOS8700 accelerometer plus magnetometer. It supports direct raw reads, scale, and sampling-frequency configuration for I2C and SPI transports; the file explicitly notes that buffer, trigger, and IRQ support are still TODO.

## Important APIs/Data Structures
- `struct fxos8700_data` stores the regmap, unused trigger pointer, and a DMA-aligned 3-axis big-endian buffer.
- `fxos8700_regmap_config` defines 8-bit registers/values and read/write access tables.
- `fxos8700_channels[]` exposes 3-axis accelerometer, 3-axis magnetometer, and timestamp channels.
- `fxos8700_accel_scale[]` and `fxos8700_odr[]` encode supported accelerometer full-scale values and output data rates.
- `fxos8700_read_raw()` and `fxos8700_write_raw()` implement the IIO direct mode API.
- `fxos8700_core_probe()` is exported for bus wrappers.

## Control Flow
Core probe allocates an IIO device, saves the regmap, initializes the chip, registers a cleanup action, fills channel/info metadata, and registers the IIO device. Chip initialization verifies `WHO_AM_I`, briefly activates sensors, enters standby to program hybrid accelerometer/magnetometer mode, disables magnetometer max/min and threshold functions, sets accelerometer range to 8G, and enables maximum ODR in active mode.

Raw reads bulk-read all three axes from either accelerometer or magnetometer output registers to avoid mixed samples, select the requested axis, convert big-endian data, right-shift 14-bit accelerometer values, and sign-extend. Scale and ODR writes temporarily place the chip in standby when required before updating configuration.

## Dependencies
- Uses regmap, bitfield helpers, IIO core, IIO sysfs attributes, and module support.
- Transport wrappers provide regmaps through `fxos8700_i2c.c` and `fxos8700_spi.c`.
- Uses definitions local to this file for register addresses, bit masks, scale, and ODR tables.

## Integration Points
- Exported `fxos8700_regmap_config` is consumed by I2C and SPI wrappers.
- Exported `fxos8700_core_probe()` registers the common IIO device for either bus.
- Sysfs availability attributes advertise accelerometer/magnetometer sampling frequencies and scales.

## Risks
- The driver has no mutex around direct read/write sequences; concurrent sysfs operations could interleave active/standby transitions.
- `fxos8700_set_scale()` may return `-EINVAL` after putting the device into standby if the requested scale is unsupported, leaving active state unrestored.
- The magnetometer scale is fixed and write attempts fail by design.
- Timestamp channel exists but no buffer support is implemented in this file.

## Test/Build Signals
- Build coverage should include both I2C and SPI wrappers linking against exported core symbols.
- Runtime signals include correct `WHO_AM_I` values `0xC7` or `0xC4`, IIO registration, raw accel/magn reads, scale changes only for accelerometer, ODR reads/writes, and cleanup returning the device to inactive mode.

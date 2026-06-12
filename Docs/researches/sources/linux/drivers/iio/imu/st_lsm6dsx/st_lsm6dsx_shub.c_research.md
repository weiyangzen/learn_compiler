# Research: sources/linux/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_shub.c

## Purpose

This file implements support for the embedded I2C sensor hub present in some ST LSM6DSx IMUs. It discovers supported external magnetometers, configures one-shot and FIFO reads through the IMU's slave channels, exposes external sensors as IIO devices, and coordinates hub transactions with accelerometer-driven timing.

## Important APIs/Data Structures

- `st_lsm6dsx_ext_dev_table[]` describes supported external magnetometers, including I2C addresses, WHOAMI registers, ODR/full-scale tables, power controls, BDU/temp-compensation registers, and output registers.
- `st_lsm6dsx_shub_read_output()`, `st_lsm6dsx_shub_read()`, and `st_lsm6dsx_shub_write()` perform hub read/write operations through SLV0.
- `st_lsm6dsx_shub_master_enable()` enables the accelerometer trigger and hub master.
- `st_lsm6dsx_shub_set_enable()` configures SLV1-3 FIFO channels, ODR, power state, and master enable.
- `st_lsm6dsx_shub_read_raw()` and `st_lsm6dsx_shub_write_raw()` implement IIO ABI for external devices.
- `st_lsm6dsx_shub_probe()` discovers and allocates external IIO devices.

## Control Flow

- Probe iterates the external device table and calls `st_lsm6dsx_shub_check_wai()` to read each candidate WHOAMI through the hub.
- For each found device, an external IIO device is allocated with magnetometer channels, initialized with BDU/temp-compensation/offset-cancellation settings, and stored in `hw->iio_devs[EXT*]`.
- One-shot raw reads enable the external sensor and hub master, wait one slave ODR period, perform a SLV0 read from the channel address, disable the sensor, and return the sample.
- Buffer enable configures SLV1-3 read slots for all enabled external devices, programs slave ODR and power, then enables hub master operation.
- External sampling-frequency writes validate both the slave ODR and the accelerometer ODR needed to drive hub transactions.

## Dependencies

- Shared LSM6DSX state, settings, page switching, and accelerometer enable helpers.
- Regmap access to primary and secondary register pages.
- IIO core, sysfs attributes, and FIFO watermark callback from the core/buffer code.
- Sensor-hub settings supplied by the selected chip's `st_lsm6dsx_settings` entry.

## Integration Points

- Called from `st_lsm6dsx_probe()` when hub master registers exist and firmware does not set `st,disable-sensor-hub`.
- External IIO devices participate in the same FIFO and enable masks as internal accelerometer/gyroscope devices.
- FIFO data for external sensors is read either through pattern slots or tagged external FIFO tags handled by `st_lsm6dsx_buffer.c`.

## Risks

- Hub transactions rely on the accelerometer as the trigger source; disabling or changing accelerometer ODR affects external sensor timing.
- Page switching is required for many hub registers, so missing `page_lock` coverage would corrupt accesses.
- `st_lsm6dsx_shub_config_channels()` uses the enabling sensor's I2C address when filling channel config, so ordering and current sensor state must match expected external-device layout.
- Only LIS2MDL and LIS3MDL-style magnetometer entries are present in the local external device table.
- One-shot read error paths can return before disabling the hub master if a late operation fails.

## Test/Build Signals

- Build signal: linked into the composite `st_lsm6dsx` module.
- Discovery signal: supported external magnetometer WHOAMI reads should allocate `<imu>_magn` IIO devices.
- ABI signal: external devices should expose raw, scale, sampling-frequency, and available-value sysfs entries.
- FIFO signal: enabling an external buffer should configure SLV channels and push external magnetometer samples through the shared FIFO path.
- Disable signal: external sensor power and ODR fields should be cleared when buffers or direct reads finish.

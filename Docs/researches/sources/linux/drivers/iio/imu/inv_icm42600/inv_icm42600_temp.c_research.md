# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600_temp.c

## Purpose
This file implements the shared temperature-channel read helper for ICM-426xx accel and gyro IIO devices. It exposes raw temperature data plus scale and offset conversion values in the IIO ABI.

## Important APIs/data structures
- `inv_icm42600_temp_read_raw()` is the exported helper used by sensor `read_raw()` implementations.
- `inv_icm42600_temp_read()` enables the temperature sensor and reads `INV_ICM42600_REG_TEMP_DATA`.
- The conversion constants report scale `7.548309` milli-degrees per count and offset `3312`.

## Control flow
For raw reads, the helper validates `IIO_TEMP`, resumes runtime PM, takes `st->lock`, enables temperature sensing through `inv_icm42600_set_temp_conf()`, bulk reads the big-endian raw register, converts to signed 16-bit, rejects the invalid sentinel with `-EBUSY`, unlocks, and autosuspends. Scale and offset reads return fixed values without touching hardware.

## Dependencies
It depends on `inv_icm42600.h` for shared state, register definitions, temp configuration, invalid-data sentinel, and regmap access. It depends on `inv_icm42600_temp.h` for the public declaration and channel contract, plus kernel mutex, runtime PM, regmap, and IIO APIs.

## Integration points
Both accel and gyro IIO devices can include the temperature channel macro and delegate temperature `read_raw()` cases here. FIFO temperature handling remains in the sensor-specific parse code; this file handles direct sysfs-style reads only.

## Risks
Temperature data is invalid when both accel and gyro are off, so callers must preserve the `-EBUSY` distinction. Raw register endianness must stay aligned with the channel scan type. Enabling temperature may have sleep requirements hidden in `inv_icm42600_set_temp_conf()`.

## Test/build signals
Build signals are successful linkage from gyro/accel files to `inv_icm42600_temp_read_raw()`. Runtime signals include valid `in_temp_raw`, `in_temp_scale`, and `in_temp_offset` values, plus expected `-EBUSY` behavior if direct reads occur while the chip cannot provide temperature data.

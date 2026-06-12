# Research: sources/linux/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_i3c.c

## Purpose

This file implements the I3C transport driver for selected ST LSM6DSx devices. It matches I3C manufacturer/part IDs, creates an I3C regmap, and delegates device setup to the shared LSM6DSx core without an IRQ line.

## Important APIs/Data Structures

- `st_lsm6dsx_i3c_ids[]` maps I3C IDs to `ST_LSM6DSO_ID` and `ST_LSM6DSR_ID`.
- `st_lsm6dsx_i3c_probe()` matches the I3C ID, initializes an 8-bit regmap, and calls `st_lsm6dsx_probe()`.
- `st_lsm6dsx_driver` registers the I3C driver with shared PM ops.

## Control Flow

- I3C core matches the device against `st_lsm6dsx_i3c_ids`.
- Probe initializes `devm_regmap_init_i3c()` using an 8-bit register/value config.
- The shared probe is called with IRQ `0`, causing the core to rely on software-triggered buffers when no hardware IRQ is available.

## Dependencies

- I3C device core and regmap-I3C backend.
- Shared LSM6DSx core symbols and PM ops.
- I3C device ID matching.

## Integration Points

- Supports I3C IDs for LSM6DSO and LSM6DSR variants listed in the ID table.
- Reuses all core IIO, FIFO capability detection, sensor-hub, and mount-matrix handling after regmap setup.
- Since no IRQ is supplied, integration naturally follows the core's non-IRQ buffer path.

## Risks

- `i3c_device_match_id()` is assumed to return a valid ID because probe should only run after matching; a defensive NULL check is not present.
- No IRQ is passed to the core, so hardware FIFO interrupt behavior is unavailable through this transport as written.
- Only two I3C device IDs are listed, even though the core supports many LSM6DSx-family devices.

## Test/Build Signals

- Build signal: module registration through `module_i3c_driver(st_lsm6dsx_driver)`.
- Match signal: listed I3C IDs should map to the correct hardware IDs.
- Probe signal: I3C regmap setup followed by core probe should register accelerometer and gyroscope IIO devices.
- Buffer signal: with IRQ `0`, software-triggered buffer setup should be used.

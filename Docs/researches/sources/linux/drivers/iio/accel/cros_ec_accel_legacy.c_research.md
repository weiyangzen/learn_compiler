# Research: sources/linux/drivers/iio/accel/cros_ec_accel_legacy.c

## Purpose

This platform driver exposes older ChromeOS EC accelerometer data through IIO. It supports legacy EC access paths using either the memory-mapped/LPC sensor reader or a motionsense dump command and presents fixed-scale, fixed-frequency accelerometer channels.

## Important APIs/Data Structures

The driver uses `struct cros_ec_sensors_core_state` as its private state via common ChromeOS EC sensor helpers. `cros_ec_accel_legacy_read_cmd()` issues `MOTIONSENSE_CMD_DUMP` for two legacy sensors. `cros_ec_accel_legacy_read()`, `write()`, and `read_avail()` implement IIO info callbacks. `cros_ec_accel_legacy_channels[]` defines X/Y/Z plus timestamp channels with axis rotation.

## Control Flow

Probe allocates an IIO device, calls `cros_ec_sensors_core_init()`, chooses a data-read function based on whether `cmd_readmem` exists, sets channels and info, adjusts display-lid signs for `accel-display`, and registers through `cros_ec_sensors_core_register()`. Raw reads lock `cmd_lock`, read one channel through the selected EC access path, and apply sign mapping. Calibration writes are accepted as no-ops for compatibility with existing calibration scripts.

## Dependencies

The file depends on ChromeOS EC protocol/platform data, `cros_ec_sensors_core`, IIO buffer and triggered-buffer helpers, and the EC motionsense command ABI. It does not talk to a physical accelerometer directly.

## Integration Points

The platform driver name and alias are `cros-ec-accel-legacy`. It integrates with EC sensor core registration, common ext_info, and common capture helpers. Userspace sees hard-coded 10 Hz sampling frequency and a fixed scale derived from 10 bits per g.

## Risks

The driver assumes two legacy sensors in command-dump mode and saves/restores `sensor_num` around the command. Axis rotation and display sign inversion are policy choices that must match ChromeOS legacy expectations. Calibration writes silently succeed without changing hardware, which is intentional but can confuse generic tooling.

## Test/Build Signals

Build requires ChromeOS EC sensor core support. Runtime checks include platform probe, raw reads through both LPC and command paths where available, `in_accel_sampling_frequency_available`, fixed scale reporting, display-lid sign inversion, and triggered buffer capture through the common EC sensor path.

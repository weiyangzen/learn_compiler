# Research: sources/linux/drivers/iio/pressure/cros_ec_baro.c

## Purpose
This file implements an IIO pressure driver for barometer sensors exposed through the ChromeOS Embedded Controller motion-sensor hub. It translates EC motion-sense commands into IIO raw, scale, sampling-frequency, and buffered data interfaces.

## Important APIs/Data Structures
- `struct cros_ec_baro_state` embeds `cros_ec_sensors_core_state` and stores pressure/timestamp channels.
- `cros_ec_baro_read()` handles raw pressure and scale, delegating other attributes to the common EC sensor core.
- `cros_ec_baro_write()` updates pressure range/scale through EC commands and delegates other writes.
- `cros_ec_baro_probe()` initializes EC sensor core integration and builds channel metadata.

## Control Flow
Probe obtains the parent EC device, allocates an IIO device, initializes the shared EC sensor core, configures one pressure channel plus timestamp, assigns the EC read callback, and registers through `cros_ec_sensors_core_register()`. Reads and writes hold the EC command lock, issue motion-sense commands for raw/range operations, or delegate to shared helpers.

## Dependencies
- ChromeOS EC protocol and motion-sense command structures.
- IIO core, kfifo/triggered buffer support, and shared `cros_ec_sensors_core` helpers.
- Platform device enumeration under ID `cros-ec-baro`.

## Integration Points
- Depends on `IIO_CROS_EC_SENSORS_CORE` via Kconfig.
- Uses `cros_ec_sensors_capture` and `cros_ec_sensors_push_data` for buffered capture.
- PM hooks come from `cros_ec_sensors_pm_ops`.

## Risks
- The driver assumes `state->core.type` is `MOTIONSENSE_TYPE_BARO`; other types fail probe.
- Scale handling depends on EC range semantics and `CROS_EC_SENSOR_BITS`.
- Command lock coverage is essential because raw, scale, and delegated operations reuse shared EC command buffers.

## Test/Build Signals
- Build requires `CONFIG_IIO_CROS_EC_BARO` and ChromeOS EC sensor core support.
- Runtime tests should verify EC-backed raw pressure reads, range/scale writes, sample-frequency availability, and buffered capture.
- Probe failures with "No CROS EC device found" indicate missing parent EC setup.

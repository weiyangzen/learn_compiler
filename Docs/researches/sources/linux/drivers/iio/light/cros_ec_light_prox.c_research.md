# Research: sources/linux/drivers/iio/light/cros_ec_light_prox.c

## Purpose
`cros_ec_light_prox.c` exposes ChromeOS EC light and proximity motion-sense sensors through IIO. It represents one EC-provided light or proximity channel plus a timestamp channel for buffered operation.

## Important APIs/Data Structures
`struct cros_ec_light_prox_state` embeds `struct cros_ec_sensors_core_state` and an array of two IIO channel specs. `cros_ec_light_prox_info` handles direct reads/writes and delegates common attributes to the ChromeOS EC sensors core. The probe path relies heavily on `cros_ec_sensors_core_init()`, `cros_ec_sensors_core_register()`, `cros_ec_sensors_read_cmd()`, and `cros_ec_sensors_push_data()`.

## Control Flow
Probe allocates the IIO device, initializes the shared EC sensor core, builds a channel dynamically based on `state->core.type`, appends a timestamp channel, sets `read_ec_sensors_data`, and registers through the core helper. Reads take the EC command mutex. Proximity raw reads and light processed reads call `cros_ec_sensors_read_cmd()` for the scan index. Calibration bias and scale use EC host commands `MOTIONSENSE_CMD_SENSOR_OFFSET` and `MOTIONSENSE_CMD_SENSOR_RANGE`; other masks are forwarded to the core. Writes update offset/range through the same EC command interface or delegate common controls.

## Dependencies
The driver depends on platform devices created by ChromeOS EC, the cros_ec sensors core, EC motion sense command structures, IIO buffers, kfifo/trigger helpers, and the common cros_ec PM ops.

## Integration Points
Platform IDs are `cros-ec-prox` and `cros-ec-light`. Userspace receives either `IIO_LIGHT` processed lux or `IIO_PROXIMITY` raw data, calibration controls, sampling frequency, and buffered timestamped data through the shared EC sensor path.

## Risks
Only one sensor data channel is represented; additional EC light sources are intentionally merged by firmware. Calibration arrays are indexed by scan index but only offset element 0 is exchanged with the EC, so extending channel count would need care. Correctness depends on EC firmware command semantics and core locking.

## Test/Build Signals
Build with ChromeOS EC sensor core, IIO buffers, and platform support. Runtime tests should probe both platform IDs, read raw/processed data, read/write calibration bias and scale, read/write core sampling attributes, and verify buffered capture with timestamp.

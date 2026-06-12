# Research: sources/linux/drivers/iio/accel/mma7455_core.c

## Purpose
This file implements the bus-independent IIO driver core for the Freescale MMA7455L/MMA7456 3-axis accelerometer. It supports 10-bit raw acceleration, fixed scale, selectable sample frequency, and triggered buffer capture.

## Important APIs/Data Structures
`struct mma7455_data` stores the regmap and an aligned scan buffer. `mma7455_channels[]` defines X/Y/Z signed little-endian 10-bit channels plus timestamp. `mma7455_core_regmap` is exported for wrappers. Exported lifecycle functions are `mma7455_core_probe()` and `mma7455_core_remove()`. IIO behavior is provided by `mma7455_info`, `mma7455_read_raw()`, `mma7455_write_raw()`, and `mma7455_trigger_handler()`.

## Control Flow
Probe reads `WHOAMI`, rejects nonmatching IDs, allocates the IIO device, enters measure mode, sets up a triggered buffer, and registers the IIO device. Raw reads reject access while buffering, wait for data-ready via `mma7455_drdy()`, bulk read the axis register, and sign-extend to 10 bits. Sample frequency reads/writes map CTL1 bandwidth state to 125 or 250 Hz. Triggered buffer capture waits for data-ready, bulk reads X/Y/Z, and pushes a timestamped scan. Remove unregisters, cleans the buffer, and returns the device to standby.

## Dependencies
The core depends on regmap, IIO core, IIO sysfs attributes, triggered buffers, trigger consumers, delay helpers, and module export namespaces.

## Integration Points
`mma7455_i2c.c` and `mma7455_spi.c` use the exported regmap config and lifecycle functions. Userspace sees direct mode raw/scale/sample-frequency attributes and can enable a full XYZ scan mask for buffered data.

## Risks
The driver intentionally omits 8-bit mode, interrupts, offset calibration, and events. Probe writes measure mode without checking the return value, so a failed mode write may only surface during later reads. `mma7455_drdy()` waits a bounded three 20 ms retries, which can fail on slow or misconfigured hardware.

## Test/Build Signals
Export symbols use namespace `IIO_MMA7455`; wrappers must import it. Runtime validation should cover ID mismatch, direct read rejection while buffered, sample-frequency writes, trigger buffer reads, and standby on removal.

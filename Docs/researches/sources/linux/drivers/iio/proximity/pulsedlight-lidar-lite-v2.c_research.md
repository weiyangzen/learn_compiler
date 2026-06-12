# Research: sources/linux/drivers/iio/proximity/pulsedlight-lidar-lite-v2.c

## Purpose
This file implements an I2C IIO driver for PulsedLight/Garmin LIDAR-Lite v2/v3 distance sensors. It starts single measurements, polls status, reads a 16-bit distance, exposes direct raw and buffered readings, and uses runtime PM to power the device down between samples.

## Important APIs/Data Structures
`struct lidar_data` stores the IIO device, I2C client, selected transfer function, and whether native I2C word-read mode is available. The channel table has one unsigned 16-bit `IIO_DISTANCE` channel with raw/scale plus a timestamp. Transfer abstraction chooses either a two-message I2C transaction or repeated SMBus write/read byte operations.

## Control Flow
Probe allocates the IIO device, chooses transfer mode based on adapter functionality, sets channel/info metadata, installs a triggered buffer, registers the IIO device, and enables runtime autosuspend. Measurement resumes the device, writes the acquire bit, polls status up to ten times, rejects invalid/out-of-range status with `-EINVAL`, reads the measurement when ready, and autosuspends. The trigger handler performs the same measurement and pushes a timestamped scan on success.

## Dependencies
The driver depends on I2C or SMBus byte/word functionality, IIO triggered buffers, runtime PM, endian conversion, and sleep/delay helpers. Runtime suspend/resume writes the power-control register and waits for regulator/FPGA settling on resume.

## Integration Points
I2C IDs are `lidar-lite-v2` and `lidar-lite-v3`; OF compatibles are `pulsedlight,lidar-lite-v2` and `grmn,lidar-lite-v3`. IIO userspace gets raw distance with scale 0.01 m per LSB. The driver has a TODO for interrupt mode and signal strength reporting, so all data readiness is polling-based.

## Risks
The SMBus fallback performs one register-address write and one byte read per byte because the device needs a STOP between address and data; adapter behavior matters. Polling uses a fixed ten-try loop with 1-2 ms sleeps, so slow measurements return `-EIO`. `iio_push_to_buffers_with_ts()` uses `iio_get_time_ns()` rather than the poll function timestamp in the trigger handler. Runtime PM errors can break reads before issuing the acquire command.

## Test/Build Signals
Build requires I2C, IIO triggered buffers, and runtime PM. Tests should verify both transfer paths, invalid status handling, polling timeout, direct-read/buffer mutual exclusion through `iio_device_claim_direct()`, autosuspend power register writes, and v2/v3 ID matching.

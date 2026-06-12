# Research: sources/linux/drivers/iio/gyro/ssp_gyro_sensor.c

## Purpose
This file implements the Samsung Sensor Platform gyroscope IIO frontend, exposing sensor-hub gyroscope data as three angular velocity channels with buffered samples.

## Important APIs/Data Structures
- `ssp_gyro_channels[]` defines X/Y/Z angular velocity channels.
- `ssp_gyro_read_raw()` and `ssp_gyro_write_raw()` delegate sampling-frequency and scale access to SSP sensor helpers.
- `ssp_process_gyro_data()` copies hub-provided sample bytes into the IIO buffer.
- `ssp_gyro_probe()` registers the SSP-backed IIO device.

## Control Flow
Platform probe allocates an IIO device, binds it to the SSP sensor hub, configures channels, scan mask, buffer setup, and sensor processing callback, then registers the IIO device. Samples are delivered by the SSP common layer into `ssp_process_gyro_data()`.

## Dependencies
The driver depends on platform-device support, IIO core/buffer support, and the common Samsung SSP sensor framework namespace `IIO_SSP_SENSORS`.

## Integration Points
The gyro Makefile builds this file under `CONFIG_IIO_SSP_SENSORS_COMMONS`. It does not directly access hardware registers; it integrates through SSP common callbacks and data structures.

## Risks
The driver trusts SSP-provided data layout and channel count. Any mismatch between hub firmware sample format and IIO channel scan format corrupts buffered output. Scale/frequency writes depend on SSP common validation.

## Test/Build Signals
Build with SSP sensor common support. Runtime signals include platform probe, IIO registration under `ssp-gyroscope`, readable/writable frequency/scale via SSP helpers, and buffered three-axis samples from the sensor hub.

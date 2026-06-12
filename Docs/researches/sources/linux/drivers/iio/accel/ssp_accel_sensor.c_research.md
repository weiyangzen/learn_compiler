# Research: sources/linux/drivers/iio/accel/ssp_accel_sensor.c

## Purpose

This file implements the Samsung Sensor Platform accelerometer IIO consumer. It does not talk directly to accelerometer hardware; instead it registers an IIO device backed by the SSP sensorhub framework and exposes three-axis acceleration samples, buffered data, and sampling-frequency control.

## Important APIs/Data Structures

- `SSP_ACCEL_NAME` names the platform driver and IIO device as `ssp-accelerometer`.
- `enum ssp_accel_3d_channel` assigns scan indexes for X, Y, Z, and timestamp.
- `ssp_acc_channels` uses SSP channel macros for three modified IIO acceleration channels and a timestamp channel.
- `struct ssp_sensor_data`, allocated as IIO private data, stores the sensor type and `process_data` callback consumed by the common SSP IIO layer.
- `ssp_accel_iio_info` exposes `ssp_accel_read_raw()` and `ssp_accel_write_raw()` for `IIO_CHAN_INFO_SAMP_FREQ`.

## Control Flow

- Probe allocates the IIO device, initializes `struct ssp_sensor_data`, assigns channel metadata and scan masks, sets up a kfifo buffer, registers the IIO device, then calls `ssp_register_consumer()`.
- Sampling-frequency reads get the current SSP delay with `ssp_get_sensor_delay()` and convert it to an IIO frequency pair with `ssp_convert_to_freq()`.
- Sampling-frequency writes convert the requested frequency to a delay with `ssp_convert_to_time()` and pass it to `ssp_change_delay()`.
- Sensorhub sample delivery enters `ssp_process_accel_data()`, which delegates payload parsing and buffer push to `ssp_common_process_data()`.
- Buffer enable and disable are delegated to `ssp_common_buffer_postenable()` and `ssp_common_buffer_postdisable()`.

## Dependencies

- The SSP common sensor framework from `linux/iio/common/ssp_sensors.h` and `../common/ssp_sensors/ssp_iio_sensor.h`.
- IIO core and kfifo buffer support.
- Platform driver registration and parent device driver data containing `struct ssp_data`.

## Integration Points

- The driver is instantiated as a platform device named `ssp-accelerometer`.
- It depends on the parent SSP controller exposing sensor delays, change-delay operations, and data dispatch.
- Userspace interacts through an IIO accelerometer with buffered X/Y/Z samples and sampling-frequency attributes.
- The module imports the `IIO_SSP_SENSORS` namespace, making the SSP common helper boundary explicit.

## Risks

- The parent lookup uses `indio_dev->dev.parent->parent`; changes in SSP device hierarchy can break frequency operations.
- The write path stores `ssp_convert_to_time()` output in `ret` before calling `ssp_change_delay()`, so invalid conversion results must be represented in a form the SSP helper expects.
- Data size is fixed to `SSP_ACCELEROMETER_SIZE`; mismatch with sensorhub firmware payload format would corrupt buffered samples.
- Registration order matters: `ssp_register_consumer()` is intentionally after IIO setup.

## Test/Build Signals

- Build signal: the platform driver compiles only with SSP common sensor headers and kfifo buffer support available.
- Probe signal: kfifo buffer setup, IIO device registration, and SSP consumer registration all succeed.
- Runtime signal: sampling-frequency reads/writes round-trip through SSP delay conversion without `accel sensor enable fail` logs.
- Buffer signal: enabled buffers receive three-axis samples with timestamps from the SSP common processing path.

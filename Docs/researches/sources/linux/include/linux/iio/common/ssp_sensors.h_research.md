# Research: sources/linux/include/linux/iio/common/ssp_sensors.h

## Purpose
This header defines common constants, sensor IDs, and control APIs for Samsung Sensor Platform IIO sensor drivers.

## Important APIs/Data Structures
It defines per-sensor sample sizes, `enum ssp_sensor_type`, forward-declared `struct ssp_data`, and `struct ssp_sensor_data` with a `process_data` callback, sensor type, and receive buffer. APIs register an IIO consumer and enable, disable, read delay, or change delay for a sensor.

## Control Flow
SSP IIO drivers register a sensor consumer, enable the hub sensor with a delay, process received buffers through the callback, and disable or change delay as requested.

## Dependencies
It includes `linux/iio/iio.h` and relies on SSP hub definitions for the opaque `struct ssp_data`.

## Integration Points
Accelerometer, gyroscope, magnetometer, pressure, proximity, light, step, rotation vector, and heart-rate hub-backed IIO drivers share this header for registration and sample control.

## Risks
Hub sample formats must match the expected sensor type and fixed sample sizes. Delay changes must stay synchronized with hub state and IIO buffer expectations.

## Test/Build Signals
Build SSP IIO sensor drivers. Runtime signals include hub probe, per-sensor registration, buffered sample delivery, direct reads, and suspend/resume interaction with the hub.

# Research: sources/linux/drivers/iio/common/scmi_sensors/scmi_iio.c

## Purpose
This driver exposes ARM SCMI sensor protocol accelerometer and gyroscope sensors as IIO devices. It supports direct raw reads, scale metadata, sample-frequency read/write and availability, kfifo buffering, and SCMI sensor-update notifications.

## Important APIs/Data Structures
`struct scmi_iio_priv` stores SCMI sensor ops, protocol handle, sensor info, IIO device pointer, mutex, buffer array, notifier block, and available-frequency array. Key routines are `scmi_iio_sensor_update_cb()`, buffer enable/disable ops, `scmi_iio_set_odr_val()`, `scmi_iio_read_raw()`, `scmi_alloc_iiodev()`, and `scmi_iio_dev_probe()`.

## Control Flow
Probe gets SCMI sensor protocol ops, iterates all SCMI sensors, filters for 3-axis accelerometer or gyroscope units, allocates an IIO device, maps axis names to X/Y/Z modifiers, builds sample-frequency availability from SCMI intervals, registers a sensor-update notifier, sets up a kfifo buffer, and registers the IIO device. Buffer enable configures sensor and timestamping; callbacks push notification readings to IIO buffers.

## Dependencies
It depends on ARM SCMI protocol APIs, IIO core/kfifo/buffer APIs, mutexes, notifier callbacks, kernel unit/time helpers, and field-prep macros for SCMI sensor configuration.

## Integration Points
The SCMI device ID is `{ SCMI_PROTOCOL_SENSOR, "iiodev" }`. It creates one IIO device per supported SCMI sensor and registers for `SCMI_EVENT_SENSOR_UPDATE`.

## Risks
Only 3-axis accelerometer and gyroscope sensors are supported; others are skipped silently. Axis modifier parsing assumes axis names end in `_X`, `_Y`, or `_Z`. Sample-frequency conversion uses integer scaling and must avoid zero intervals. Direct reads enable and then disable the sensor, and errors during disable are returned.

## Test/Build Signals
Build requires SCMI protocol and IIO kfifo support. Runtime checks include discovery of supported sensors, raw 64-bit reads, scale values from axis scale, sample-frequency read/write/availability for list and range intervals, notification-driven buffered samples with timestamps, and graceful `-ENODEV` when no supported sensors exist.

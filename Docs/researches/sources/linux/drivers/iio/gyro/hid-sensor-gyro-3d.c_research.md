# Research: sources/linux/drivers/iio/gyro/hid-sensor-gyro-3d.c

## Purpose
This file implements an IIO driver that exposes HID Sensor Hub 3D gyroscope reports as angular velocity channels with buffered samples and HID sensor trigger integration.

## Important APIs/Data Structures
- `struct gyro_3d_state` stores common HID sensor attributes, channel metadata, callback handle, scale/pre-offset state, timestamp, and scan buffer.
- `gyro_3d_channels[]` defines X/Y/Z angular velocity channels and timestamp.
- `gyro_3d_read_raw()` and `gyro_3d_write_raw()` expose raw, scale, offset, sampling frequency, and hysteresis controls through HID sensor helper APIs.
- `gyro_3d_proc_event()` and `gyro_3d_capture_sample()` handle HID report events and sample capture.

## Control Flow
Probe allocates channel specs, parses HID report metadata, adjusts scan masks to report sizes, configures common HID attributes, registers callbacks, sets up the HID sensor trigger, and registers the IIO device. HID sample callbacks update channel buffer slots; event callbacks push buffered samples with the captured timestamp.

## Dependencies
The driver depends on `HID_SENSOR_HUB`, `HID_SENSOR_IIO_COMMON`, `HID_SENSOR_IIO_TRIGGER`, IIO buffer support, and HID sensor usage/report helper APIs.

## Integration Points
Kconfig `HID_SENSOR_GYRO_3D` builds `hid-sensor-gyro-3d.o`. The platform driver matches HID sensor gyroscope usage IDs and integrates with HID sensor hub callbacks rather than direct I2C/SPI bus access.

## Risks
Report parsing determines channel sizes and bit masks; unusual HID descriptors can affect sign extension and scan layout. Enable/report-state writes are routed through common HID attributes and must coordinate with trigger state. Scale and offset semantics depend on HID unit exponent parsing.

## Test/Build Signals
Build with HID sensor hub and IIO HID common/trigger support. Runtime signals include successful report parsing, callback registration, readable raw/scale/offset/sampling attributes, and buffered X/Y/Z samples when HID events arrive.

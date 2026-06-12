# Research: sources/linux/drivers/iio/magnetometer/hid-sensor-magn-3d.c

## Purpose
This file implements the HID Sensor Hub platform driver that exposes a 3D compass/magnetometer as an IIO device. It dynamically maps HID report fields to IIO magnetic flux, rotation/north, and timestamp channels.

## Important APIs/Data Structures
`struct magn_3d_state` stores HID callbacks, common HID sensor attributes, per-field attribute metadata, dynamically allocated IIO sample storage, channel value pointers, scale/offset metadata, and timestamp. Static address arrays list HID usages for magnetic flux axes, north headings, and timestamps. IIO hooks are `magn_3d_read_raw()` and `magn_3d_write_raw()`, while HID callbacks are `magn_3d_capture_sample()` and `magn_3d_proc_event()`.

## Control Flow
Probe parses common HID sensor attributes, copies them for rotation attributes, scans the HID report for supported usages, allocates exactly the needed IIO channel array and aligned sample buffer, sets scale metadata, sets up a HID/IIO trigger, registers the IIO device, and registers sensor-hub callbacks. Samples are captured by usage ID into the buffer; the event callback pushes the buffered sample when data-ready is set.

## Dependencies
The driver depends on HID Sensor Hub, HID sensor IIO common helpers, HID sensor triggers, IIO buffers, platform-device registration, and HID usage definitions.

## Integration Points
It registers as platform driver `HID-SENSOR-200083`, imports namespace `IIO_HID`, and uses `hid_sensor_pm_ops`. IIO exposes raw values, shared scale/offset/sample-frequency/hysteresis attributes, and writable sample-frequency/hysteresis controls through HID feature reports.

## Risks
The dynamic channel setup depends on HID descriptor correctness; missing or negative report IDs cause raw reads to fail. Raw sample casting assumes `raw_data` is large and aligned enough for `u32`/`s64` accesses. Different sensitivity fields for flux and rotation are handled specially, so descriptor variations can expose incorrect hysteresis metadata.

## Test/Build Signals
Build with `CONFIG_HID_SENSOR_MAGNETOMETER_3D`, HID sensor hub, and IIO buffer support. Runtime tests should probe a HID compass device, validate dynamic channel count, direct raw reads, scale/offset/hysteresis/sample-frequency attributes, trigger setup, callback sample pushes, timestamp conversion, and remove cleanup.

# Research: sources/linux/include/linux/hid-sensor-hub.h

## Purpose
This header defines the HID sensor hub core interface used by HID sensor client drivers, especially IIO-facing accelerometer, gyro, ALS, proximity, and similar drivers.

## Important APIs/Data Structures
Key structures are `hid_sensor_hub_attribute_info`, `sensor_hub_pending`, `hid_sensor_hub_device`, `hid_sensor_hub_callbacks`, and `hid_sensor_common`. APIs cover open/close, callback registration, attribute lookup, sync/async raw reads, feature get/set, common attribute parsing, sampling frequency, hysteresis, scale formatting, timestamps, batch mode, and report latency.

## Control Flow
Client drivers register callbacks by usage ID. The hub core parses HID reports, calls `capture_sample` for fields, calls `send_event` after sample batches, and uses pending/completion state for synchronous reads. Common helpers map HID feature fields to IIO state.

## Dependencies
It includes `linux/hid.h`, `linux/hid-sensor-ids.h`, and IIO headers for devices and triggers.

## Integration Points
It bridges HID report parsing, platform devices spawned for individual sensors, runtime PM-oriented sensor state, and IIO channels/triggers.

## Risks
Incorrect report IDs, field indexes, unit exponents, or signedness can produce wrong sensor values. Callback registration/removal must be synchronized with device removal and pending reads.

## Test/Build Signals
Build HID sensor hub and IIO sensor clients. Runtime tests should validate feature reports, polling intervals, sensitivity/hysteresis conversions, timestamp scaling, suspend/resume callbacks, and event delivery.

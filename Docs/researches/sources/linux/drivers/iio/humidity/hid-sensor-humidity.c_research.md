# Research: sources/linux/drivers/iio/humidity/hid-sensor-humidity.c

## Purpose
This platform IIO driver bridges HID sensor hub atmospheric humidity reports into IIO raw, scale, offset, sampling-frequency, hysteresis, buffered sample, and trigger interfaces.

## Important APIs/Data Structures
- `struct hid_humidity_state` embeds HID common attributes, humidity report metadata, scan storage, scale fields, and offset.
- `humidity_channels` defines one humidity channel and a soft timestamp.
- `humidity_callbacks` connects HID hub sample capture and event delivery to IIO buffering.
- `humidity_read_raw()`, `humidity_write_raw()`, and `humidity_parse_report()` implement IIO/HID translation.

## Control Flow
Probe parses HID common attributes, duplicates and adjusts channel scan bits based on report size, parses the humidity report, sets up a HID sensor trigger, registers callbacks, and registers the IIO device. Raw reads power the sensor, request a synchronized HID raw value, and power it down. Callback capture stores samples; send-event pushes buffered data when data-ready is set.

## Dependencies
Uses HID sensor hub APIs, HID sensor trigger helpers, platform devices, IIO buffers, common HID sensor include path, and the `IIO_HID` namespace.

## Integration Points
Matches platform ID `HID-SENSOR-200032`. Integrates with HID usage `HID_USAGE_SENSOR_HUMIDITY` and atmospheric humidity usage. PM is delegated to `hid_sensor_pm_ops`.

## Risks
`humidity_capture_sample()` casts raw data directly to `s32`, so report size/sign parsing must match storage assumptions. Callback registration uses a static callback struct with per-probe `pdev`, which is typical for these drivers but sensitive to multi-instance behavior. Scale/offset correctness depends on HID descriptor metadata.

## Test/Build Signals
Build requires `CONFIG_HID_SENSOR_HUMIDITY`, HID sensor hub, common IIO HID helpers, and IIO buffer support. Runtime signals include report-parse success, trigger setup, callback registration, and buffered sample delivery.

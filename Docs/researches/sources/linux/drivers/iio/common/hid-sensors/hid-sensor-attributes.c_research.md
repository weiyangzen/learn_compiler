# Research: sources/linux/drivers/iio/common/hid-sensors/hid-sensor-attributes.c

## Purpose
This file provides shared attribute parsing and unit conversion helpers for HID sensor IIO drivers. It turns HID feature-report metadata into IIO sample frequency, hysteresis, scale, timestamp, report latency, and common attribute state.

## Important APIs/Data Structures
`unit_conversion[]` maps HID usage/unit pairs to IIO scale values. Exported helpers include `hid_sensor_read_poll_value()`, sample-frequency read/write functions, raw hysteresis read/write functions, `hid_sensor_format_scale()`, `hid_sensor_convert_timestamp()`, report-latency helpers, `hid_sensor_batch_mode_supported()`, and `hid_sensor_parse_common_attributes()`.

## Control Flow
Consumer drivers call `hid_sensor_parse_common_attributes()` during probe. It discovers report interval, report state, power state, sensitivity fields, timestamp units, and report latency attributes from HID feature/input reports. Runtime read/write helpers use `sensor_hub_get_feature()` and `sensor_hub_set_feature()` to access the matching report fields.

## Dependencies
It depends on HID sensor hub APIs, IIO core types, kernel unit constants, integer power helpers, and HID unit/exponent conversion helpers.

## Integration Points
Exports are split across `IIO_HID_ATTRIBUTES` and `IIO_HID` namespaces for use by HID IIO sensor drivers and the trigger module. The parsed `struct hid_sensor_common` state is later consumed by power and trigger code.

## Risks
VTF conversion and exponent adjustment are arithmetic-heavy and can silently lose precision or overflow if new unit sizes/exponents are unexpected. Several helpers reject negative values even if a HID device reports them. Timestamp conversion currently uses only the integer scale component from `hid_sensor_format_scale()`.

## Test/Build Signals
Build should export all namespace symbols. Runtime validation includes HID sensors with different units, report intervals in milliseconds and seconds, sensitivity fields at common and per-axis addresses, batch-mode report latency, and timestamp conversion correctness.

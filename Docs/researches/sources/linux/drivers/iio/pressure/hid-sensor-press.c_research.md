# Research: sources/linux/drivers/iio/pressure/hid-sensor-press.c

## Purpose
This file implements the HID sensor hub pressure IIO driver. It maps HID atmospheric pressure reports into IIO raw, scale, offset, sampling-frequency, hysteresis, and buffered timestamped samples.

## Important APIs/Data Structures
- `struct press_state` stores HID callbacks, common HID sensor attributes, pressure attribute metadata, scan buffer, scale fields, offset, and timestamp.
- `press_channels` defines one pressure channel plus software timestamp.
- `press_parse_report()` discovers report metadata and scales from HID descriptors.
- `press_capture_sample()` stores report samples, while `press_proc_event()` pushes buffered data.

## Control Flow
Probe allocates an IIO device, parses common HID attributes, duplicates/modifies channel metadata based on descriptor sample size, sets up the HID trigger, registers the IIO device, then registers sensor-hub callbacks. Direct raw reads power the sensor, synchronously fetch pressure from the report, and power it back down. Callback flow captures pressure and timestamp fields, then pushes a scan record when the hub reports data ready. Remove unregisters callbacks, the IIO device, and the trigger.

## Dependencies
- HID sensor hub APIs, HID sensor trigger/common helpers, IIO core and buffers, and platform driver infrastructure.
- Imports namespace `IIO_HID`.
- Platform ID is `HID-SENSOR-200031`.

## Integration Points
- Kconfig symbol `HID_SENSOR_PRESS` selects HID/IIO common trigger helpers.
- Sampling frequency and hysteresis read/write use shared HID sensor helper functions.
- Descriptor-derived scale/bit width keeps the IIO channel aligned with firmware report format.

## Risks
- `press_capture_sample()` casts raw data directly to `u32`/`s64`, so descriptor size and alignment assumptions are important.
- Timestamp reuse logic only sets a fallback timestamp if HID timestamp was not captured.
- Direct raw reads depend on power-state transitions around synchronous report fetches.
- Incorrect HID report metadata leads to wrong realbits, scale, or report ID.

## Test/Build Signals
- Build requires HID sensor hub and selected HID IIO common helpers.
- Runtime tests should check descriptor parsing, raw pressure fetch, scale/offset, sample-frequency/hysteresis writes, buffered events, and remove cleanup.

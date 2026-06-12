# Research: sources/linux/drivers/rtc/rtc-hid-sensor-time.c

## Purpose
This file implements an RTC read-only driver for HID Sensor Time devices. It obtains time fields from HID sensor reports and registers them through the RTC class.

## Important APIs and Data Structures
- `struct hid_time_state` stores HID callbacks, common attributes, per-channel attribute metadata, a protected last-time buffer, a completion, and the RTC device.
- `hid_time_capture_sample()` decodes individual year/month/day/hour/min/sec samples.
- `hid_time_proc_event()` publishes a complete report into `last_time` and completes waiters.
- `hid_time_rtc_ops` exposes only `.read_time`.

## Control Flow
Probe parses HID common attributes, validates that all required time fields share one report and have supported sizes/units, registers sensor-hub callbacks, opens the HID sensor device, starts HID I/O early, and registers the RTC. `read_time()` reinitializes the completion, requests a raw value for the year usage to trigger a report containing all fields, waits up to six seconds, copies the last completed time under spinlock, and returns timeout or signal errors when appropriate. Remove closes the sensor hub and removes callbacks.

## Dependencies
The driver depends on HID sensor hub APIs, IIO HID namespace import, platform-device plumbing, RTC core, completions, and spinlocks. It has no set-time, alarm, or nvmem functionality.

## Integration Points
It binds to platform ID `HID-SENSOR-2000a0`. User space gets a read-only RTC named `hid-sensor-time` backed by HID sensor reports. The driver starts HID device I/O before RTC registration so RTC core reads can work during registration.

## Risks
All time fields must be in a single report; devices splitting fields are rejected. The raw value helper reads host-endian integer data directly from byte buffers, so it assumes the HID sensor hub provides suitable layout. A malformed report can leave partial `time_buf` contents until the event completes. Read latency can be up to six seconds on timeout.

## Test/Build Signals
Build with HID sensor hub and RTC support. Runtime checks should validate report parsing errors for unsupported layouts, successful callback registration/open, `read_time()` completion under normal reports, and clean callback removal on driver detach.

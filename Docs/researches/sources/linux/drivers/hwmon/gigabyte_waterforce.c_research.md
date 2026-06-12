# Research: sources/linux/drivers/hwmon/gigabyte_waterforce.c

## Purpose

This HID hwmon driver exposes Gigabyte AORUS Waterforce X-series AIO cooler telemetry through the hwmon subsystem. It reads coolant temperature, fan RPM, pump RPM, fan duty, and pump duty from USB HID reports, and optionally exposes firmware version through debugfs.

## Important APIs/Data Structures

- `struct waterforce_data` is the driver state: HID device, hwmon device, debugfs dentry, shared output buffer, cached sensor values, completions, mutexes, spinlock, firmware version, and cache timestamp.
- `waterforce_hwmon_ops` implements `.is_visible`, `.read`, and `.read_string`; `waterforce_chip_info` maps one temperature channel, two fan channels, and two PWM channels.
- `waterforce_write_expanded()` fills a fixed 6144-byte HID output report with a short command and zero padding.
- `waterforce_raw_event()` parses incoming firmware-version and status reports and completes waiters.

## Control Flow

- `waterforce_probe()` allocates state, parses and starts the HID device, opens it, allocates the report buffer, initializes synchronization primitives, requests firmware version, registers the hwmon device, and creates debugfs if a firmware version was received.
- A hwmon read calls `waterforce_get_status()`. It serializes status requests, reuses cached values for `STATUS_VALIDITY`, reinitializes the completion under a spinlock, sends `get_status_cmd`, and waits for a matching raw event.
- `waterforce_raw_event()` distinguishes firmware and status reports by the first two bytes. Status reports update cached temperature, RPM, and duty values, complete `status_report_received`, and refresh `updated`.
- `waterforce_remove()` removes debugfs, unregisters hwmon, closes HID I/O, and stops the HID hardware.

## Dependencies

- HID core for probing, output reports, raw event delivery, and hidraw compatibility.
- hwmon core for generated sensor attributes from `struct hwmon_chip_info`.
- `completion`, `mutex`, `spinlock`, `jiffies`, and `get_unaligned_le16()` for request/response synchronization and parsing.
- debugfs for the optional `firmware_version` file.

## Integration Points

- Matches USB vendor/product `0x1044:0x7a4d`.
- Exposes hwmon attributes named under `waterforce`: `temp1_input`, `temp1_label`, `fan1/2_input`, `fan1/2_label`, and `pwm1/2`.
- Keeps `HID_CONNECT_HIDRAW` enabled so existing userspace HID tooling can still talk to the device.
- debugfs directory name combines `gigabyte_waterforce` and the HID device name.

## Risks

- HID report size is fixed at 6144 bytes; device or firmware variants with shorter report expectations could fail output reports.
- The raw event path can be triggered by hidraw userspace as well as this driver, so completion reinitialization and status serialization are critical.
- PWM values are read-only duty reports scaled from percent to 0-255; writes are not supported.
- Firmware version debugfs appears only if the firmware query succeeds, so absence of the file is not necessarily probe failure.

## Test/Build Signals

- Build should include HID, hwmon, debugfs, and unaligned helpers without unresolved symbols.
- Probe success is visible through a `waterforce` hwmon device after the matching USB HID device appears.
- Runtime read tests should verify cache reuse within two seconds and a fresh HID request after cache expiry.
- Debug signal: `firmware_version` appears only after a successful firmware report and should match the two-byte parsed version.

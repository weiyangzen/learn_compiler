# Research: sources/linux/drivers/hwmon/asus_rog_ryujin.c

## Purpose
This HID hwmon driver supports the ASUS ROG Ryujin II 360 AIO cooler. It reads coolant temperature, pump/internal fan speeds, controller fan speeds, and duty values from custom HID reports, and allows fixed PWM writes for pump, internal fan, and controller fans.

## Important APIs and Data Structures
`struct rog_ryujin_data` stores the HID device, hwmon device, report completions, cached temperature/speed/duty arrays, a shared report buffer, and cache timestamp. Command arrays define the protocol for cooler status, cooler duty, controller speed, controller duty, and set-duty operations. The hwmon API is implemented by `rog_ryujin_is_visible()`, `rog_ryujin_read()`, `rog_ryujin_read_string()`, and `rog_ryujin_write()`.

It uses `hid_hw_output_report()`, `hid_hw_start(... HID_CONNECT_HIDRAW)`, `hid_hw_open()`, raw HID events, completions, spinlocks, `get_unaligned_le16()`, and `hwmon_device_register_with_info()`.

## Control Flow
Probe parses and starts HID, opens the device, allocates a 65-byte report buffer, initializes completions, and registers the `rog_ryujin` hwmon device. Reads call `rog_ryujin_get_status()`, which refreshes all four status/duty reports if the cache is older than 1500 ms. Each command reinitializes the expected completion, sends an expanded HID report, and waits for the matching raw event.

`rog_ryujin_raw_event()` filters reports by prefix, decodes report-specific offsets into cached arrays, and completes the relevant wait. Writes convert pwm 0-255 to device percent for cooler pump/internal fan channels, preserve the other cooler duty by first reading current duty, and send set commands. Controller duty is written directly.

## Dependencies
The driver depends on the HID bus, ASUS USB vendor/product ids, hwmon, completions, spinlocks, and raw event delivery. It uses `late_initcall()` so a built-in driver initializes after HID support.

## Integration Points
It exposes one temperature channel, six fan channels, and three PWM channels. HID raw access remains enabled so userspace tools can coexist, but the completion logic is designed to ignore unrelated reports when possible. Labels are static arrays for coolant, pump, internal fan, and controller fan channels.

## Risks
The protocol distinguishes real zero duty from write-confirmation zero reports with completion state, which can be ambiguous if hidraw userspace talks to the device concurrently. There is no explicit mutex around command execution, so overlapping hwmon reads/writes would need scrutiny. Cache freshness depends on `jiffies` and report arrival ordering.

The local source contains an extra duplicated `return ret;` in the status refresh path and a duplicated controller duty assignment; the former may affect build/control-flow review.

## Test/Build Signals
Build should cover HID, hwmon, unaligned access, and late init. Runtime validation should confirm all expected reports arrive within `STATUS_VALIDITY`, labels match channels, PWM writes update cached values, hidraw coexistence does not satisfy the wrong completion, and removal unregisters hwmon before closing/stopping HID.

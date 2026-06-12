# Research: sources/linux/drivers/hid/hid-kysona.c

## Purpose
This driver supports Kysona M600 and related VXE Dragonfly R1 Pro mice by polling vendor HID reports for wireless online state and battery information, then exposing that data as a Linux power-supply battery device.

## Important APIs/Data Structures
- `struct kysona_drvdata` stores the HID device, online flag, power-supply descriptor/device, battery capacity, charging flag, voltage, and delayed polling work.
- `kysona_battery_props[]` exposes status, present, capacity, scope, model name, voltage, and online properties.
- `kysona_online_request[]` and `kysona_battery_request[]` are 17-byte output reports used to request status reports.
- `kysona_m600_fetch_online()` and `kysona_m600_fetch_battery()` send those reports with `hid_hw_raw_request()`.
- `kysona_raw_event()` decodes online report ID 3 and battery report ID 4.
- `kysona_battery_probe()` registers the power supply and starts the periodic delayed work.
- `kysona_devices[]` matches Kysona M600 dongle/wired and VXE Dragonfly R1 Pro dongle/wired IDs.

## Control Flow
`kysona_probe()` requires USB HID, allocates driver data with devres, parses the HID descriptor, and starts hardware with `HID_CONNECT_DEFAULT`. It only registers the battery on USB interface number 1. Battery setup initializes default capacity and voltage, creates a named `POWER_SUPPLY_TYPE_BATTERY`, links it to the HID device, sends initial online and battery requests, and schedules `battery_work`.

Every `BATTERY_TIMEOUT_MS` interval, `kysona_battery_timer_tick()` sends both status requests and reschedules itself. Incoming reports pass through `kysona_raw_event()`, which updates `online`, `battery_capacity`, `battery_charging`, and big-endian-looking voltage bytes. `kysona_battery_get_property()` returns those cached values to power-supply sysfs readers. Remove cancels the delayed work if a battery was registered and stops HID hardware.

## Dependencies
- HID core parse/start/raw-request/raw-event/remove APIs from `<linux/hid.h>`.
- USB interface inspection from `<linux/usb.h>`.
- Power-supply registration and properties from the kernel power-supply subsystem.
- Delayed work, devres allocation, and device naming helpers.
- Device IDs from `hid-ids.h`.

## Integration Points
- The driver integrates with USB HID interface numbering; only interface 1 creates a battery device.
- Power-supply userspace reads battery data through sysfs/uevents after `devm_power_supply_register()`.
- `power_supply_powers()` associates the battery with the HID device for power relationship reporting.
- Generic HID input remains active because the driver starts with `HID_CONNECT_DEFAULT`.

## Risks
- `kysona_raw_event()` updates cached battery data but does not call `power_supply_changed()`, so consumers may rely on polling rather than notifications.
- The probe error log for `kysona_battery_probe()` prints `ret` from the prior successful operation rather than the battery probe's return value.
- Online and battery reports are matched only by size and first two bytes; malformed packets of the same shape can update state.
- Voltage parsing uses `(data[8] << 8) | data[9]`, so endianness must match the device protocol.
- The periodic work sends raw output reports indefinitely while registered; remove must cancel it before stopping hardware, which this file does.

## Test/Build Signals
- Build success requires Kysona and VXE IDs in `hid-ids.h` and power-supply APIs.
- Runtime validation should check that interface 1 creates a `kysona-*-battery` power supply and that capacity, online, status, and voltage update after reports.
- USB disconnect/remove should cancel delayed work without raw-request attempts after `hid_hw_stop()`.
- Wired and dongle variants should be checked because the online property may differ by transport state.

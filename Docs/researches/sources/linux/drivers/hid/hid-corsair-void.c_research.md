# Research: sources/linux/drivers/hid/hid-corsair-void.c

## Purpose

`hid-corsair-void.c` supports Corsair Void wired and wireless headsets. It exposes firmware versions, microphone-up state, sidetone control, wireless alerts, USB wireless status, and headset battery data through sysfs, USB/HID requests, and the Linux power-supply subsystem.

## Important APIs/Data Structures

- `struct corsair_void_drvdata` stores the HID/device pointers, generated battery name, wired/wireless mode, sidetone limit, cached battery/microphone/connection/firmware state, optional `power_supply`, delayed status/firmware work, and battery work flags.
- `struct corsair_void_battery_data` stores status, presence, capacity, and capacity level.
- Report IDs `0x64` and `0x66` carry status and firmware data; request IDs `0xC9`, `0xCA`, and `0xFF` request status, alerts, and sidetone changes.
- Sysfs attributes expose `fw_version_receiver`, `fw_version_headset`, `microphone_up`, `sidetone_max`, and write-only `send_alert` and `set_sidetone`.

## Control Flow

Probe validates USB transport, allocates state, sets wired/wireless behavior and sidetone maximum, initializes unknown battery and wireless state, parses reports, builds a power-supply descriptor, initializes work, creates the sysfs group, starts HID hardware, and schedules delayed status and firmware refresh requests. Raw events decode status reports into microphone state, connection state, and battery state, then decode firmware reports into version fields. Wireless connect/disconnect transitions schedule battery add/remove work and firmware refresh or reset cached wireless data. Sidetone writes use a USB control message for wired devices and a HID feature report for wireless devices. Remove stops hardware, cancels work, unregisters battery if present, cancels delayed refreshes, and removes sysfs.

## Dependencies

The driver depends on HID core, USB helpers, `power_supply`, workqueues, bitfield helpers, byte order helpers, module infrastructure, and `hid-ids.h`. It calls `usb_set_wireless_status()` for receiver connection state and uses both `hid_hw_raw_request()` and `usb_control_msg_send()`.

## Integration Points

The HID table covers many Corsair Void, Void Pro, and Void Elite wired and wireless product IDs using `driver_data` to distinguish type. It integrates with power-supply as a headset battery, with sysfs for controls and firmware data, with USB wireless status for receiver state, and with HID raw event dispatch for incoming status reports.

## Risks

The raw report parser assumes expected report sizes and byte positions; it does not check `size` before indexing, relying on matching report IDs and device behavior. Battery add/remove/update is asynchronous and flag-based, so ordering matters during disconnect and removal. Wireless battery capacity is known to be approximate while charging, and unknown statuses reset data. Sysfs operations return `-ENODEV` when disconnected, which userspace must tolerate. Separate wired and wireless sidetone protocols increase testing matrix size.

## Test/Build Signals

The module registers with `module_hid_driver(corsair_void_driver)` and exports a HID table. Runtime validation should cover probe for wired and wireless IDs, sysfs attribute creation, delayed status/firmware requests, battery registration and updates, USB wireless status transitions, microphone-up reads, alert sending, sidetone range enforcement and request format, and cleanup of work and power-supply devices on unplug.

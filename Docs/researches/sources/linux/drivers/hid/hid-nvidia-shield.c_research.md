# Research: sources/linux/drivers/hid/hid-nvidia-shield.c

## Purpose

This driver supports NVIDIA SHIELD peripherals, currently the Thunderstrike controller over USB and Bluetooth. It replaces generic HID behavior with controller-specific host command handling, Android consumer-key mapping, force-feedback haptics, a blue LED class device, power-supply reporting, and sysfs identity attributes.

## Important APIs and Data Structures

The core data model is `struct shield_device`, which stores the `hid_device`, common firmware and board metadata, initialization flags, and a `power_supply_dev`. Thunderstrike extends it with `struct thunderstrike`, adding an IDA-allocated instance id, input force-feedback device, LED class device, power-supply cache, timer, work item, host-command DMA buffer, and spinlocks.

Host commands use packed request and response layouts: `struct thunderstrike_hostcmd_req_report` and `struct thunderstrike_hostcmd_resp_report`, both asserted to `THUNDERSTRIKE_HOSTCMD_REPORT_SIZE`. Payload structs cover board info, haptics, battery, charger, LED state, and firmware version. Public kernel integrations include `hid_driver`, `input_ff_create_memless`, `led_classdev_register`, `power_supply_register`, `timer_setup`, and sysfs `DEVICE_ATTR_RO` attributes.

## Control Flow

`shield_probe()` parses the HID descriptor, identifies the product, creates a Thunderstrike instance, starts HID input, opens the device, and requests initial device information. `thunderstrike_create()` allocates state, initializes locks and work, assigns an ID, creates haptics, power-supply, and LED subdevices, then arms the stats timer support.

Output to the device is serialized through `thunderstrike_hostcmd_req_work_handler()`. Callers set bits in `update_flags`, schedule `hostcmd_req_work`, and the worker emits one or more HID output reports with `hid_hw_raw_request()`. Raw input reports enter `shield_raw_event()`, which dispatches to `thunderstrike_parse_report()`. That validates report id and size, decodes `cmd_id`, updates cached state, and sets initialization flags. Battery and charger statistics are periodically refreshed by `thunderstrike_psy_stats_timer_handler()`.

Removal closes HID, unregisters subdevices, deletes the timer, cancels work, stops hardware, and frees the IDA id.

## Dependencies

The file depends on HID core, input, force feedback when `CONFIG_NVIDIA_SHIELD_FF` is enabled, LED class, power supply, IDA allocation, timers, workqueues, spinlocks, and device ids from `hid-ids.h`. It uses little-endian helpers and kernel bit operations to parse wire-format host command responses.

## Integration Points

The HID binding table matches NVIDIA Thunderstrike by USB vendor/product over both Bluetooth and USB. The input mapping hook remaps Android consumer-page usages to Linux keys such as `KEY_PLAYPAUSE`, volume keys, `BTN_MODE`, and `BTN_SELECT`. Sysfs exposes `firmware_version`, `hardware_version`, and `serial_number` through the driver's device attribute group. The power-supply device is named per Thunderstrike id and associated with the HID device through `power_supply_powers()`.

## Risks

The host-command protocol is size- and id-sensitive; unexpected report sizes fail parsing. Haptics and power-supply state are shared across workqueue, timer, sysfs, and raw-event paths, so the spinlock boundaries are important. `shield_remove()` calls `thunderstrike_destroy()` before deleting the timer and canceling work, which is a lifecycle area to inspect carefully if changing teardown ordering. Charger and battery conversions encode device-specific constants and assumptions about thermistor math and voltage units.

## Test and Build Signals

Build coverage requires the HID NVIDIA SHIELD driver and, for haptics, `CONFIG_NVIDIA_SHIELD_FF`. Useful runtime signals are successful probe logs, sysfs identity values becoming initialized after host-command replies, LED brightness changes reaching hardware, FF rumble producing host-command haptics reports, and power-supply capacity/status updates after the five-minute timer or initial refresh.

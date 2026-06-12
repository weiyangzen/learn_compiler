# Research: sources/linux/drivers/hid/hid-input.c

## Purpose
This file is the generic HID-to-Linux-input translation layer. It maps parsed HID report usages into `input_dev` capabilities, registers input devices for HID collections, handles incoming HID values as evdev events, manages keyboard keycode remapping, sends LED output reports, negotiates resolution multipliers, and optionally exposes HID battery strength through the power-supply subsystem.

## Important APIs/Data Structures
- `hidinput_connect()`, `hidinput_disconnect()`, and `hidinput_reset_resume()` are the exported lifecycle entry points used by HID core/transport drivers.
- `hidinput_hid_event()` and `hidinput_report_event()` are the event delivery path from decoded HID reports into the input subsystem.
- `hidinput_configure_usage()` is the central mapping switch over HID usage pages such as keyboard, button, generic desktop, digitizer, consumer, battery, telephony, LED, and vendor pages.
- `hid_keyboard[256]`, `hid_hat_to_axis[]`, and `hidinput_usages_priorities[]` encode core mapping tables and stylus/touch ordering priorities.
- Keymap support is implemented by `hidinput_getkeycode()`, `hidinput_setkeycode()`, `hidinput_find_key()`, and `hidinput_locate_usage()`.
- Battery support, when `CONFIG_HID_BATTERY_STRENGTH` is enabled, uses `struct hid_battery`, `hid_battery_quirks[]`, `hidinput_setup_battery()`, `hidinput_get_battery_property()`, and `hidinput_update_battery()`.
- LED support uses `hidinput_get_led_field()`, `hidinput_count_leds()`, `hidinput_led_worker()`, and `hidinput_input_event()`.

## Control Flow
`hidinput_connect()` initializes the HID input list and LED work item, checks whether the device has an input application unless forced, scans feature reports for battery and driver feature mappings, and walks input/output reports to allocate or reuse `struct hid_input` instances. Each report field is passed through `hidinput_configure_usages()`, which marks multitouch slots, assigns priorities, and calls `hidinput_configure_usage()` for every usage.

During configuration, device-specific driver hooks run before and after generic mapping through `input_mapping` and `input_mapped`. If a usage is accepted, the file sets the relevant `evbit`, `keybit`, `relbit`, `absbit`, `ledbit`, or other capability bits and initializes absolute-axis parameters and resolutions. Populated input devices then pass through optional `input_configured` and are registered with `input_register_device()`.

At runtime, decoded values enter `hidinput_hid_event()`. It handles battery pseudo-events, hat switch conversion, logical range clamping/null-state filtering, stylus tool state, high-resolution scroll accumulation, relative volume emulation, key scancodes, inversion quirks, and final `input_event()` emission. `hidinput_report_event()` emits `input_sync()` across registered inputs unless disabled by quirk.

For outbound LEDs, input-layer `EV_LED` writes call `hidinput_input_event()`, update the matching HID output field, and schedule `hidinput_led_worker()`, which sends either a low-level SET_REPORT request or a raw output report.

## Dependencies
- Kernel HID core structures and helpers from `<linux/hid.h>` and `<linux/hid-debug.h>`, including reports, fields, usages, collections, quirks, `hid_hw_request()`, `hid_hw_raw_request()`, and report buffer helpers.
- Linux input subsystem APIs for `struct input_dev`, event capabilities, keymaps, absolute parameters, force-feedback forwarding, and device registration.
- Optional power-supply integration under `CONFIG_HID_BATTERY_STRENGTH`.
- Device and vendor identifiers from `hid-ids.h` for battery quirks.
- Workqueue, allocation, bitmap, list, and time helpers supplied by the kernel.

## Integration Points
- HID drivers can customize mapping through `struct hid_driver` callbacks: `input_mapping`, `input_mapped`, `feature_mapping`, and `input_configured`.
- Transport drivers are used indirectly through `hid->ll_driver->request`, `hid_hw_output_report()`, `hid_hw_raw_request()`, `hid_hw_open()`, and `hid_hw_close()`.
- The input subsystem sees one or more `input_dev` instances per HID device depending on `HID_QUIRK_MULTI_INPUT`, `HID_QUIRK_INPUT_PER_APP`, applications, and report IDs.
- The power-supply subsystem receives per-report battery devices named from the HID unique ID or kernel device name.
- Exported LED helpers can be used by other HID code to discover output LED fields and count active LEDs.

## Risks
- Mapping changes are high blast radius because this file defines default behavior for many HID keyboards, mice, touchpads, tablets, gamepads, remotes, and vendor devices.
- Duplicate usage handling deliberately ignores duplicates unless `HID_QUIRK_INCREMENT_USAGE_ON_DUPLICATE` is set; changing that policy can expose bogus axes or hide legitimate controls.
- Stylus and touch handling depends on ordering priorities, `report->tool`, `tool_active`, and quirks such as `HID_QUIRK_NOTOUCH` and `HID_QUIRK_NOINVERT`; regressions can produce stuck touch/tool events.
- Battery probing can issue GET_REPORTs to devices, so quirk coverage matters for hardware that hangs, reports absent batteries, or only reports battery after activity.
- LED output is asynchronous and reads field state without HID-core locking; correctness relies on each scheduled worker producing a valid report and later workers correcting stale state.
- Resolution multiplier negotiation writes feature reports during connect and reset-resume; devices with broken feature reports depend on quirks such as `HID_QUIRK_NO_INIT_REPORTS`.

## Test/Build Signals
- Build coverage includes the exported symbols, optional `CONFIG_HID_BATTERY_STRENGTH`, and optional `CONFIG_HID_KUNIT_TEST` inclusion of `hid-input-test.c`.
- Runtime success is visible through evdev devices with expected capabilities, correct keymaps, working LED updates, and no duplicate-usage debug warnings.
- Battery behavior can be checked through power-supply sysfs entries and `power_supply_changed()` updates after input or feature reports.
- HID reset-resume paths should renegotiate resolution multipliers without losing scroll or pointer behavior.
- Regression testing should cover keyboards, high-resolution wheels, hat switches, digitizers/styli, multitouch slot reports, consumer controls, output LEDs, and devices with driver-specific mapping callbacks.

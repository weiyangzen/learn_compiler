# Research: sources/linux/drivers/hid/hid-magicmouse.c

## Purpose

`hid-magicmouse.c` implements Apple Magic Mouse and Magic Trackpad support for Bluetooth and USB variants, including Magic Mouse 1/2/USB-C and Magic Trackpad 1/2/USB-C. The driver enables vendor multitouch reports, decodes touch packets, configures multitouch input devices, emulates middle button and scroll wheel behavior for Magic Mouse devices, handles Magic Trackpad buttonpad behavior, normalizes USB and Bluetooth naming for newer trackpads, and periodically fetches USB battery reports where supported.

## Important APIs and Data Structures

- Module parameters control behavior: `emulate_3button`, `emulate_scroll_wheel`, `scroll_speed`, `scroll_acceleration`, and `report_undeciphered`. `param_set_scroll_speed()` constrains scroll speed to the accepted range.
- Report IDs distinguish packet formats: `TRACKPAD_REPORT_ID`, `TRACKPAD2_USB_REPORT_ID`, `TRACKPAD2_BT_REPORT_ID`, `MOUSE_REPORT_ID`, `MOUSE2_REPORT_ID`, and `DOUBLE_REPORT_ID`.
- Coordinate and resolution constants define absolute input ranges for Magic Mouse, Magic Trackpad, and Magic Trackpad 2 devices.
- `struct magicmouse_sc` is driver state. It stores the input device, quirk field, touch count, scroll acceleration state, per-touch position/scroll tracking for up to 16 IDs, tracking ID mapping, the HID device, delayed multitouch enable work, and a battery timer.
- `magicmouse_emit_touch()` decodes one touch record for the current product family and reports multitouch slot state plus optional scroll and raw MSC data.
- `magicmouse_raw_event()` parses full input reports, dispatches individual touches, emits buttons and relative motion for mice, syncs trackpad frames, handles double reports recursively, and consumes reports it fully handles.
- `magicmouse_setup_input()` configures input capabilities, multitouch slots, absolute ranges, button properties, scroll capabilities, pressure, event rates, and optional raw MSC reporting.
- `magicmouse_enable_multitouch()` sends the correct feature report to switch a device into multitouch mode.
- `magicmouse_driver` registers `.probe`, `.remove`, `.report_fixup`, `.raw_event`, `.event`, `.input_mapping`, and `.input_configured`.

## Control Flow

Probe allocates `struct magicmouse_sc`, initializes scroll acceleration, delayed work, quirk data, and driver data, parses the HID descriptor, and starts HID hardware with default connections. For USB Magic Mouse 2 and Magic Trackpad 2 variants it also sets up a timer to periodically fetch battery reports and performs an initial fetch.

Some USB Magic Mouse 2 and USB Magic Trackpad 2 paths return early after generic HID setup and battery handling. Other paths require `msc->input` to have been captured during input mapping, then register the expected touch report ID with `hid_register_report()`, set a nominal report size, and send the feature report that enables multitouch reports. Magic Mouse 2 treats an `-EIO` response as an expected transport quirk and schedules delayed retry work.

Input setup is split between `magicmouse_input_mapping()` and `magicmouse_input_configured()`. Mapping records the first input device in `msc->input` and suppresses relative HID mappings for trackpads because they do not provide useful relative data after switching to multitouch mode. Configuration calls `magicmouse_setup_input()`, which creates 16 multitouch slots and adjusts capabilities per product.

Raw reports are decoded by `magicmouse_raw_event()`. Trackpad 1 and trackpad 2 reports have 4-byte or 12-byte prefixes followed by 9-byte touch records. Magic Mouse reports have 6-byte or 14-byte prefixes followed by 8-byte touch records, with a special size-8 no-touch mouse packet for Magic Mouse 2. `DOUBLE_REPORT_ID` contains two embedded reports, so the function validates the embedded length and recursively processes both subreports.

Each touch flows through `magicmouse_emit_touch()`. The function decodes product-specific bitfields for ID, x, y, size, orientation, major/minor axes, pressure where available, and touch state. It updates `tracking_ids` and cached per-touch state, optionally emits emulated scroll events for non-Trackpad-2 devices, increments the current touch count for down contacts, reports MT slot state, and emits absolute MT fields. Optional undeciphered state bytes are exposed as `MSC_RAW`.

Mouse button behavior uses `magicmouse_emit_buttons()`. If three-button emulation is enabled, the driver preserves an existing pressed button state, otherwise uses the only firm touch to decide left, right, or middle by x-coordinate thresholds. Button changes reset scroll acceleration. Magic Mouse raw events also report relative x/y motion from packet fields.

Trackpad raw events report `BTN_MOUSE`, run `input_mt_sync_frame()` or pointer emulation depending on generation, and sync the input device. Trackpad 2 input capabilities mark the device as a buttonpad and include pressure ranges; Trackpad 1 clears nonexistent right and middle buttons and advertises tap-count tool bits.

Removal cancels delayed multitouch work, deletes the battery timer for USB Magic Mouse 2 or Trackpad 2 variants, and stops HID hardware.

## Dependencies

The driver depends on HID core, input multitouch APIs, timer and delayed-work infrastructure, module parameters, jiffies, and optional HID battery support through `CONFIG_HID_BATTERY_STRENGTH`. Device IDs and Apple vendor IDs come from `hid-ids.h`.

It relies on HID raw feature requests (`hid_hw_raw_request`) to enable multitouch mode, HID report registration for vendor report IDs, and input core APIs for relative, absolute, key, multitouch, and MSC events.

## Integration Points

The `magic_mice` ID table matches Apple USB and Bluetooth variants. HID core invokes report fixup for USB Magic Mouse 2 and Trackpad 2 battery descriptor quirks, input mapping/configuration for input capability shaping, raw events for vendor touch packets, and `.event` for suppressing generic Magic Mouse 2 button handling after raw processing.

User-visible integration is through Linux input devices. Magic Mouse devices expose pointer motion, left/right/middle buttons depending on parameters, scroll wheel emulation, high-resolution wheel events, and multitouch slots. Trackpads expose buttonpad-style multitouch with correct absolute axes and pressure for Trackpad 2.

USB Magic Mouse 2 and Trackpad 2 battery integration uses HID battery state if configured. The timer periodically requests the battery report until the battery reaches its maximum.

## Risks

Touch parsing is product-specific bitfield decoding. Any mismatch between product ID, vendor transport, report ID, prefix length, or touch record layout can corrupt coordinates, tracking IDs, button state, or pressure.

`DOUBLE_REPORT_ID` uses recursive raw-event handling. The implementation validates sizes, but changes around report length checks must preserve protection against zero-sized or truncated embedded reports.

Scroll emulation stores per-touch previous positions and activation thresholds. Parameter changes or arithmetic mistakes can produce overly sensitive scrolling, no scrolling, wrong sign, or duplicate low and high resolution events.

Three-button emulation depends on correctly identifying a single firm touch and preserving held button state. Incorrect order of touch and click processing can make button state unstable.

Some devices return `-EIO` when enabling multitouch even though the mode switch may still work. Treating all negative returns as fatal would regress Magic Mouse 2.

Battery descriptor fixup is offset based for specific USB devices. Incorrect fixups can affect HID parsing or battery discovery.

## Test and Build Signals

Compile signals include HID callback signatures, input multitouch APIs, module parameter setup, timer helpers, delayed work, and conditional battery code. Runtime validation should cover Bluetooth and USB variants for Magic Mouse 1, Magic Mouse 2, Magic Mouse USB-C, Magic Trackpad 1, Magic Trackpad 2, and Magic Trackpad USB-C where available.

Important runtime signals are successful multitouch mode enablement, decoded multitouch slots with stable tracking IDs, correct relative motion and button reporting for mice, correct buttonpad behavior for trackpads, scroll and high-resolution scroll output when enabled, no generic HID duplicate button events for Magic Mouse 2, valid periodic battery fetches on USB second-generation devices, and safe handling of double reports and malformed report sizes.

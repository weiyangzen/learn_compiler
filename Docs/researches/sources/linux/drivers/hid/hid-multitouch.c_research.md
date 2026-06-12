# Research: sources/linux/drivers/hid/hid-multitouch.c

## Purpose

This file is the generic and vendor-quirk HID multitouch driver for touchscreens, touchpads, touch bars, and related multitouch HID devices. It converts HID digitizer reports into Linux input multitouch slots, button events, timestamps, optional haptic touchpad support, and power/latency mode changes.

## Important APIs and data structures

- `struct mt_device` is per-HID-device state: selected class, release timer, haptic pointer, HID device, slot/running flags, input mode, max contacts, touchpad/buttonpad state, and lists of applications and reports.
- `struct mt_application` tracks one HID application/report stream: usages, quirks, contact count, button state, slot flags, palm-release bitmap, contacts received/expected, report shape, scan time, timestamp, and contact-count support.
- `struct mt_usages` stores pointers into HID field values for one contact's X/Y, contact ID, tip/confidence/in-range states, dimensions, pressure, azimuth, and tool coordinates.
- `struct mt_class` groups device behavior through quirk bits, signal/noise settings, max contacts, indirect/direct role, and export policy.
- `mt_classes` maps class IDs such as default, Win8 PTP, NSMU, eGalax, Apple Touch Bar, YogaBook9i, and vendor-specific classes to quirk sets.

## Control flow

Probe chooses an `mt_class` from `id->driver_data`, allocates `mt_device`, initializes application/report lists, applies HID quirks such as no input sync, input per application, or multi-input, parses the descriptor, applies special descriptor fixes such as constant contact IDs, starts HID hardware, creates a `quirks` sysfs attribute, sets normal latency/report modes, and initializes haptics when pressure units indicate a haptic touchpad. Input mapping builds `mt_application`, `mt_report_data`, and `mt_usages` records while mapping HID digitizer usages to Linux ABS/KEY/MSC capabilities. During events, raw HID input is intercepted so complete reports can be interpreted by `mt_touch_report` and related helpers. Slot processing computes the slot from contact ID, contact number, Cypress rules, or input-mt key lookup; validates contacts using quirk-specific tip, confidence, in-range, hover, and duplicate rules; reports positions, touch area, pressure, orientation, tool type, and palm state; then frame sync emits button state, timestamps, `input_mt_sync_frame`, and `input_sync`. Timers and close paths release sticky contacts and lower latency/reporting modes.

## Dependencies

The driver depends on HID core parsing, report fixup, feature report handling, input-mt helpers, Linux input ABS/KEY/MSC capabilities, timers, sysfs attributes, optional HID haptics helpers, power-management callbacks, and device/vendor IDs from `hid-ids.h`.

## Integration points

It binds a large set of USB, I2C, Bluetooth, and generic multitouch HID IDs through `mt_devices`, plus generic `HID_GROUP_MULTITOUCH` and Win8 multitouch fallbacks. It integrates with userspace through evdev multitouch slots, touchpad buttons, timestamps, sysfs quirk inspection/update, optional haptic touchpad registration, and HID feature reports for input mode, contact count, latency, and report mode. Power integration occurs through suspend/resume/reset-resume/open/close callbacks that set latency and report delivery modes.

## Risks

The driver handles many incompatible device protocols through quirk bits, so regressions can occur when a new device matches a generic class but needs a vendor-specific rule. Slot assignment and contact validity are high-risk because wrong contact ID interpretation causes stuck fingers, duplicate contacts, or lost palm releases. Feature-report reads and mode changes are conditional and can fail on devices with broken report descriptors or `HID_QUIRK_NO_INIT_REPORTS`. Sticky-finger timers and pending palm release logic must remain synchronized with input-mt slot state. Runtime sysfs quirk changes can alter behavior across existing applications and reports.

## Test and build signals

Build signals include `module_hid_driver(mt_driver)`, `MODULE_DEVICE_TABLE`, a large HID ID table, registered callbacks for probe/remove/input mapping/input configured/event/report/report fixup/power hooks, and GPL metadata. Runtime signals include successful HID parse/start, creation of the `quirks` sysfs group, correct ABS_MT slot behavior, correct BTN_TOUCH/BTN_LEFT behavior for touchscreens and touchpads, timestamp MSC events when scan time exists, no stuck slots after timeout/remove/resume, and successful mode transitions on suspend, resume, open, and close.

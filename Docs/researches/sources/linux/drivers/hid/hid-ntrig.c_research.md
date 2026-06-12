# Research: sources/linux/drivers/hid/hid-ntrig.c

## Purpose

This file implements a HID driver for legacy N-Trig touchscreens. It filters and translates N-Trig pen, single-touch, and multitouch reports into Linux input events while exposing sysfs tunables for contact filtering and activation/deactivation slack.

## Important APIs and data structures

- Module parameters set defaults for `min_width`, `min_height`, `activate_slack`, `deactivate_slack`, `activation_width`, and `activation_height`.
- `struct ntrig_data` stores current contact fields, multitouch footer bytes, activation state, filtering thresholds, slack counters, and sensor logical/physical dimensions.
- Sysfs attributes expose sensor dimensions and writable filtering/slack thresholds.
- HID callbacks include `ntrig_input_mapping`, `ntrig_input_mapped`, `ntrig_input_configured`, `ntrig_event`, `ntrig_probe`, and `ntrig_remove`.

## Control flow

Probe applies multi-input and no-init-report quirks for matching devices with driver data, allocates and initializes `ntrig_data`, parses and starts HID, optionally wakes newer firmware through feature report `0x0a`, validates/resets device mode, reports firmware version over a USB control message when available, and creates the sysfs attribute group. Input mapping maps logical touchscreen X/Y to multitouch positions and single-touch ABS_X/ABS_Y ranges, derives sensor scaling, maps width/height to touch major/minor/orientation, and suppresses untrusted or non-input usages. Event handling accumulates each contact's X/Y/width/height/contact state, handles N-Trig-specific footer usage `0xff000002`, filters contacts by confidence and size, manages activation/deactivation slack, emits first-contact single-touch events, emits multitouch ABS events and `input_mt_sync`, and uses contact count as the end-of-frame trigger. Input configuration names pen, touchscreen, and multitouch inputs and adjusts redundant key bits. Removal removes sysfs, stops HID, and frees driver data.

## Dependencies

The driver depends on HID core, USB control messaging for firmware reporting, usbhid helpers, Linux input multitouch helpers, sysfs attributes, module parameters, slab allocation, and N-Trig IDs from `hid-ids.h`.

## Integration points

It binds multiple N-Trig USB touchscreen IDs. It integrates with evdev as separate pen, touchscreen, and multitouch inputs depending on report applications. It provides sysfs controls for physical/logical sensor dimensions and runtime tuning of contact filtering thresholds. For USB devices it also logs decoded firmware version information.

## Risks

The activation state machine is delicate: incorrect slack thresholds can delay valid touches, suppress contacts, or leave touch emulation stuck. Contact IDs are explicitly treated as untrustworthy, so slot behavior relies on frame sequencing and `input_mt_sync` rather than reliable IDs. Scaling sysfs values between physical and logical units assumes nonzero sensor dimensions, initialized defensively to one before descriptor mapping. The firmware mode path uses feature reports and may silently do nothing when reports are absent. USB-only firmware reporting is skipped on non-USB buses.

## Test and build signals

Build signals include `module_hid_driver(ntrig_driver)`, `MODULE_DEVICE_TABLE`, grabbed usage table registration, sysfs attribute declarations, module parameters, and GPL metadata. Runtime signals include successful HID parse/start, sysfs group creation, firmware-version log on USB devices, correct naming of pen/touchscreen/multitouch inputs, filtered multitouch events without stuck BTN_TOUCH, and successful cleanup of sysfs and HID hardware on removal.

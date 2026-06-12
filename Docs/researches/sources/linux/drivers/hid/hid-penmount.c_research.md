# Research: sources/linux/drivers/hid/hid-penmount.c

## Purpose

This driver provides a targeted input mapping for PenMount touchscreens. It maps the first button usage to `BTN_TOUCH` and suppresses other button usages so the touchscreen reports touch state in the Linux input model.

## Important APIs and Data Structures

The key callback is `penmount_input_mapping()`, installed as `.input_mapping` in `struct hid_driver`. It uses `hid_map_usage()` to map HID button usage 1 to `EV_KEY/BTN_TOUCH`. The device id table binds `USB_VENDOR_ID_PENMOUNT` and `USB_DEVICE_ID_PENMOUNT_6000`.

## Control Flow

During input mapping, the callback checks whether a usage is on `HID_UP_BUTTON`. If the adjusted usage index is zero, it maps the usage as `BTN_TOUCH` and returns 1 to tell HID core the usage was handled. Other button-page usages return -1, preventing default mapping. Non-button usages return 0 and continue through generic HID processing.

## Dependencies

The driver depends on HID core, module infrastructure, input event constants provided by HID/input headers, and device ids from `hid-ids.h`. It has no probe callback and relies on generic HID setup.

## Integration Points

The driver integrates only through HID input mapping. Generic HID parsing, hardware start, and input device registration remain owned by HID core. User space sees the meaningful touch button instead of generic button noise.

## Risks

The mapping assumes the relevant touchscreen contact state is the first HID button usage. If a new PenMount descriptor encodes buttons differently, valid controls could be suppressed by the `-1` path. There is no descriptor validation in this file.

## Test and Build Signals

Build validation is ordinary HID module compilation. Runtime validation is that a PenMount 6000 binds to `hid-penmount`, emits `BTN_TOUCH` events for contact, and does not expose unwanted extra button events.

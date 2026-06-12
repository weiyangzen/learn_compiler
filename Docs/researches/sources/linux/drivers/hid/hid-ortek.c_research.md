# Research: sources/linux/drivers/hid/hid-ortek.c

## Purpose

This small HID quirk driver repairs broken report descriptors for Ortek-family keyboards and related devices whose logical maximum values are too small. The supported devices include Ortek PKB-1700, Ortek WKB-2000, iHome IMAC-A210S, and a Skycable wireless presenter.

## Important APIs and Data Structures

The main API is the HID `.report_fixup` callback implemented by `ortek_report_fixup()`. It directly edits the descriptor byte array provided by HID core. The device table uses `HID_USB_DEVICE()` entries from `hid-ids.h`, and `module_hid_driver()` registers the static `struct hid_driver`.

## Control Flow

During HID parsing, HID core calls `ortek_report_fixup()`. The function checks descriptor size and exact byte positions for known malformed patterns. For Ortek-like descriptors it changes byte 55 from `0x01` to `0x92`. For the Skycable pattern it changes byte 53 from `0x01` to `0x65`. If neither pattern matches, it returns the descriptor unchanged.

## Dependencies

The file depends only on HID core, device/module infrastructure, and USB vendor/product constants from `hid-ids.h`. There are no runtime subdevices, private allocations, sysfs attributes, or raw event handlers.

## Integration Points

The integration point is early descriptor repair before generic HID input mapping consumes the descriptor. Once fixed, the standard HID input path handles the keyboard, mouse, trackpad, or presenter usages.

## Risks

The fixup relies on hard-coded descriptor offsets, so it is intentionally narrow. A device firmware variant with shifted bytes may remain unfixed, while an unrelated descriptor matching the same offsets could be modified incorrectly. The guard checks include minimum sizes and marker bytes, limiting that risk.

## Test and Build Signals

Build success requires this file to compile with HID support and the ids in `hid-ids.h`. Runtime validation is descriptor parse success, a `hid_info()` fixup message for known devices, and correct exposure of keys or pointer controls through generic HID input after the logical maximum has been repaired.

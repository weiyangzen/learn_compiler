# Research: sources/linux/drivers/hid/hid-monterey.c

## Purpose

This file provides HID quirks for Monterey/Genius KB29E-style keyboards. It fixes a report descriptor usage page error and maps several consumer-page usages to standard Linux key codes.

## Important APIs and data structures

- `mr_report_fixup` edits the report descriptor when bytes 29 and 30 match the known button/consumer-page error.
- `mr_input_mapping` maps consumer usages `0x156`, `0x157`, `0x158`, and `0x15c` to `KEY_WORDPROCESSOR`, `KEY_SPREADSHEET`, `KEY_PRESENTATION`, and `KEY_STOP`.
- `mr_devices` contains the Monterey Genius KB29E USB match.
- `mr_driver` registers descriptor fixup and input mapping callbacks.

## Control flow

When the HID core binds the device, the report descriptor is passed through `mr_report_fixup`, which changes a button usage page byte to the consumer page for the known descriptor layout. During input mapping, only consumer-page usages are handled; recognized usage IDs are mapped and cleared through `hid_map_usage_clear`, while all other usages fall back to generic HID input mapping.

## Dependencies

The file depends on HID core descriptor-fixup and input-mapping APIs, input key definitions, module infrastructure, and Monterey device IDs from `hid-ids.h`.

## Integration points

It integrates with hid-input by translating device-specific keyboard usages into standard key events. Device binding is limited to `USB_VENDOR_ID_MONTEREY` and `USB_DEVICE_ID_GENIUS_KB29E`, with autoload support through `MODULE_DEVICE_TABLE`.

## Risks

The descriptor patch is byte-offset based and only applies when the descriptor has the expected size and bytes. If a similar keyboard has a shifted descriptor, the fix will not apply. The driver handles only four special consumer usages and intentionally leaves all other behavior to generic HID handling.

## Test and build signals

Build signals are `module_hid_driver(mr_driver)`, `MODULE_DEVICE_TABLE`, and GPL metadata. Runtime signals include the descriptor-fixup info log on affected hardware and expected Linux key events for word processor, spreadsheet, presentation, and stop keys.

# Research: sources/linux/drivers/hid/hid-semitek.c

## Purpose

`hid-semitek.c` is a focused descriptor quirk driver for Semitek keyboards. It corrects interface 2 report ID `0x04`, where the device describes a bitmask as an array of keycodes.

## Important APIs/Data Structures

- `semitek_report_fixup()` checks the report descriptor size and two bytes at offsets `0x83` and `0x84`.
- `semitek_devices[]` binds the driver to `USB_VENDOR_ID_SEMITEK` and `USB_DEVICE_ID_SEMITEK_KEYBOARD`.
- `semitek_driver` registers only `.report_fixup` plus the ID table.

## Control Flow

When HID core asks for descriptor fixup, the driver checks for a 203-byte descriptor with an `Input` item at the expected offset encoded as `0x81 0x00`. If found, it logs the fixup and changes the item flags to `0x02`, turning the field into data/variable/absolute semantics suitable for a bitmask. The driver otherwise returns the original descriptor unchanged and relies on generic HID handling.

## Dependencies

The file depends only on HID core, module infrastructure, and `hid-ids.h` for the Semitek USB IDs.

## Integration Points

The driver is a pre-parse descriptor repair hook for the generic HID stack. After the one-byte patch, normal HID input handling maps the keyboard reports.

## Risks

The repair is highly specific to a known descriptor length and offset. If Semitek firmware changes the descriptor while keeping the same product ID, the fix may not apply. Conversely, a coincidental byte match in a different descriptor could change an input item, though the product table and size check keep the blast radius small.

## Test/Build Signals

Build signals include successful registration of the `semitek` HID driver. Runtime signals include a Semitek keyboard logging the descriptor fix, parsing interface 2 cleanly, and report ID `0x04` behaving as a key bitmask rather than an array.

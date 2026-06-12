# Research: sources/linux/drivers/hid/hid-macally.c

## Purpose

`hid-macally.c` is a small HID quirk driver for the Macally ikey keyboard. The device's report descriptor claims logical and usage maximums of 101, but it reports keys at usages 102 and 103 for the power and equals keys. The driver patches the descriptor before HID parsing so the generic HID input layer accepts those keys as valid.

## Important APIs and Data Structures

- `macally_report_fixup()` is the core behavior. It receives the raw report descriptor, checks that it is large enough and that two known bytes match the broken descriptor, then changes both maximum values from `0x65` to `0x67`.
- `macally_id_table` matches `USB_VENDOR_ID_SOLID_YEAR` and `USB_DEVICE_ID_MACALLY_IKEY_KEYBOARD`.
- `macally_driver` is a `struct hid_driver` with `.name`, `.id_table`, and `.report_fixup`.
- `module_hid_driver(macally_driver)` registers the driver as a HID module.

## Control Flow

When a matching keyboard is probed, HID core invokes `macally_report_fixup()` before parsing the descriptor. The function guards on `*rsize >= 60`, `rdesc[53] == 0x65`, and `rdesc[59] == 0x65`. If the descriptor matches the known faulty shape, it logs an informational message and writes `0x67` to offsets 53 and 59. It always returns the descriptor pointer for normal HID parsing.

There is no custom raw event handling, input mapping, probe, remove, or runtime state. After descriptor fixup, generic HID code handles the keyboard.

## Dependencies

The file depends on HID core and module infrastructure through `<linux/hid.h>` and `<linux/module.h>`, plus Logitech-style central USB ID constants from `hid-ids.h`. Its only HID integration point is report descriptor fixup.

## Integration Points

The patched descriptor affects generic HID parsing and input key acceptance for the Macally ikey keyboard. It integrates by expanding descriptor-declared maxima so usages 102 and 103 are not rejected. The driver does not own input devices after parsing and does not add any user-visible interface beyond normal keyboard input.

## Risks

The patch is offset based. It is safe only because it checks descriptor size and the expected byte values first, but a new firmware with a similar prefix and different descriptor layout could be missed or patched incorrectly.

The driver assumes both maximum fields should become `0x67`. If the keyboard descriptor changes to include higher usages or a different encoding, this narrow fix would not cover it.

Because the driver has no runtime behavior, failures are likely to appear as missing or unmapped keys rather than kernel errors.

## Test and Build Signals

Build coverage should confirm that the HID device IDs are defined and that the report-fixup callback signature matches HID core. Runtime validation requires the Macally ikey keyboard or descriptor replay: the log should report descriptor fixup, HID parsing should succeed, and the power and equals keys should generate usable input events.

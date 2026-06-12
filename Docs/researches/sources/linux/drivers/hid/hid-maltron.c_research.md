# Research: sources/linux/drivers/hid/hid-maltron.c

## Purpose

`hid-maltron.c` is a descriptor-replacement quirk driver for the Maltron L90 keyboard. The original USB report descriptor prevents media key events from being accepted as valid. The driver detects the exact buggy descriptor and replaces it with a patched descriptor that adds logical minimum and maximum fields to the Consumer Control report.

## Important APIs and Data Structures

- `maltron_rdesc_o` is the original buggy descriptor byte sequence. It includes system control, consumer control, and vendor-defined collections.
- `maltron_rdesc` is the patched descriptor. The consumer control collection is modified to include `Logical Minimum (0)` and `Logical Maximum (32767)` before the report count and report size fields.
- `maltron_report_fixup()` compares the incoming descriptor with `maltron_rdesc_o` and returns `maltron_rdesc` with an updated size when it matches exactly.
- `maltron_devices` matches `USB_VENDOR_ID_ALCOR` and `USB_DEVICE_ID_ALCOR_MALTRON_KB`.
- `maltron_driver` registers the HID driver with `.report_fixup`.

## Control Flow

HID core calls `maltron_report_fixup()` before parsing a matching Maltron L90 keyboard. The function first checks that the incoming descriptor size equals `sizeof(maltron_rdesc_o)` and that the full descriptor matches `maltron_rdesc_o` with `memcmp()`. If both checks pass, it logs that the descriptor is being replaced, sets `*rsize` to `sizeof(maltron_rdesc)`, and returns the patched descriptor pointer. Otherwise it returns the original descriptor unchanged.

There is no custom probe, remove, raw-event, or input-mapping logic. Generic HID handles all runtime input after descriptor parsing.

## Dependencies

The file depends on HID core, device and module headers, `memcmp()`, and USB HID IDs from `hid-ids.h`. Its only behavioral dependency is the HID report-fixup hook.

## Integration Points

The replacement descriptor changes how HID core parses the Maltron L90's Consumer Control collection, allowing media keys to be represented as valid input usages. The module integrates through `module_hid_driver(maltron_driver)` and exposes no separate user-space interface.

## Risks

The descriptor replacement is exact-match based. This avoids patching unrelated descriptors, but it also means a firmware variant with a nearly identical bug and a minor byte difference will not be fixed.

Returning a static descriptor pointer is acceptable for report fixup, but future edits must keep `*rsize` synchronized with the replacement descriptor and must not mutate the original descriptor after switching pointers.

The patched descriptor changes logical ranges for consumer controls. A bad range would surface as missing media keys, incorrectly parsed usages, or HID parser warnings.

## Test and Build Signals

Build validation should confirm the Alcor/Maltron IDs and HID callback signatures. Runtime validation requires the original Maltron L90 descriptor or device: the driver should log descriptor replacement, HID parsing should succeed, and media keys should generate accepted consumer-control input events. A nonmatching descriptor should pass through unchanged.

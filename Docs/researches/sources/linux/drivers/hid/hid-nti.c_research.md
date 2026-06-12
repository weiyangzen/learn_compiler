# Research: sources/linux/drivers/hid/hid-nti.c

## Purpose

This file provides a descriptor quirk for the Network Technologies, Inc. USB-SUN adapter for pre-USB Sun keyboards. It corrects an invalid logical maximum in the HID report descriptor so the keyboard can be interpreted correctly by generic HID input handling.

## Important APIs and data structures

- `nti_usbsun_report_fixup` checks descriptor size and two byte positions, then changes both matching bytes from `0x65` to `0xe7`.
- `nti_devices` matches `USB_VENDOR_ID_NTI` and `USB_DEVICE_ID_USB_SUN`.
- `nti_driver` registers the device table and `.report_fixup` callback.

## Control flow

When the HID core parses a matching device, it calls `nti_usbsun_report_fixup`. If the descriptor is at least 60 bytes and has the expected bad values at offsets 53 and 59, the callback logs the correction and patches both bytes. The rest of the device behavior is left to generic HID handling.

## Dependencies

The driver depends on HID core report-fixup support, module infrastructure, input/HID headers, and NTI IDs from `hid-ids.h`.

## Integration points

It integrates narrowly at descriptor-parse time for one USB device ID. After the descriptor is corrected, standard HID keyboard input paths handle the adapter.

## Risks

The fix is byte-offset based and only applies to the exact descriptor shape. If another firmware revision changes descriptor layout while preserving the logical-maximum bug, this driver may not repair it. Conversely, the value checks reduce the chance of patching unrelated descriptors.

## Test and build signals

Build signals include `module_hid_driver(nti_driver)`, `MODULE_DEVICE_TABLE`, author/description metadata, and GPL license metadata. Runtime signals include the descriptor-fixup info log and correct Sun keyboard key range behavior through generic HID input.

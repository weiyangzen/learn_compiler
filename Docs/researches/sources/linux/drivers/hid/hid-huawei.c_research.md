# Research: sources/linux/drivers/hid/hid-huawei.c

## Purpose
`hid-huawei.c` fixes the report descriptor for the Huawei CD30 keyboard. For the relevant USB interface, it replaces the descriptor with a known-good descriptor that exposes system-control and consumer-control reports.

## Important APIs/data structures
`huawei_cd30_kbd_rdesc_fixed[]` contains the replacement descriptor. `huawei_report_fixup()` checks the product ID and USB interface number, compares the current descriptor against the fixed descriptor, and returns the fixed descriptor if replacement is needed.

## Control flow
The HID core calls `.report_fixup` before descriptor parsing for matched Huawei devices. If the product is `USB_DEVICE_ID_HUAWEI_CD30KBD` and interface number is 1, the driver replaces any descriptor that differs in size or content from the fixed version. There is no custom probe or runtime event handling.

## Dependencies
The file depends on HID and USB interface APIs and `hid-ids.h` for Huawei vendor/product IDs.

## Integration points
The `huawei` HID driver matches `USB_VENDOR_ID_HUAWEI` and `USB_DEVICE_ID_HUAWEI_CD30KBD`. Its only integration point is HID descriptor replacement before normal HID parsing and input setup.

## Risks
The function assumes `hdev->dev.parent` is a USB interface. The replacement is unconditional for interface 1 when the descriptor differs, so benign firmware descriptor changes may be overwritten. Other interfaces and products receive no changes.

## Test/build signals
Build requires HID and USB. Runtime validation includes the replacement info log on affected interface 1 devices and correct system/consumer key events after parse. Descriptor tests should cover identical fixed descriptors, differing descriptors, non-interface-1 descriptors, and nonmatching products.

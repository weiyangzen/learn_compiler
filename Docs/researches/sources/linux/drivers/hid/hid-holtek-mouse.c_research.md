# Research: sources/linux/drivers/hid/hid-holtek-mouse.c

## Purpose
`hid-holtek-mouse.c` fixes report descriptors for several Holtek-based gaming mice that advertise an excessive consumer usage range beyond `HID_MAX_USAGES`. It patches usage/logical maximum bytes so descriptors parse cleanly.

## Important APIs/data structures
`holtek_mouse_report_fixup()` checks USB interface number 1, switches on product ID, validates descriptor length and specific byte positions, and changes the high byte of usage/logical maximum from `0x7f` to `0x2f`. `holtek_mouse_probe()` requires USB HID, parses the patched descriptor, and starts hardware normally.

## Control flow
The HID core invokes report fixup before parsing. Product IDs split into two descriptor-layout groups with different patch offsets. Probe then performs standard parse/start and returns errors on failure.

## Dependencies
The file depends on HID and USB interface APIs plus `hid-ids.h` for Holtek alternate mouse IDs.

## Integration points
The driver registers as `holtek_mouse` for six Holtek alternate mouse product IDs. It integrates only through descriptor fixup and standard HID input setup.

## Risks
The patch is offset-specific and only runs on interface 1. Descriptor variants under the same IDs may not match the expected offsets or may need different fixes. One ID-table line is indented differently but functionally harmless. If the descriptor is already changed, no patch occurs.

## Test/build signals
Build requires HID and USB. Runtime success is visible as successful parse/start on affected mice and an info log when the descriptor is fixed. Tests should feed both descriptor-layout groups, nonmatching descriptors, and non-interface-1 descriptors.

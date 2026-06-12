# Research: sources/linux/drivers/hid/hid-primax.c

## Purpose

This driver fixes Primax and similar keyboards that report modifier keys in the normal key array instead of the modifier byte. It rewrites raw keyboard reports so upper HID input layers receive standard boot-keyboard style modifier bits.

## Important APIs and Data Structures

The file implements one HID raw-event callback, `px_raw_event()`. The HID device table binds `USB_VENDOR_ID_PRIMAX` and `USB_DEVICE_ID_PRIMAX_KEYBOARD`. No private state is allocated.

## Control Flow

For report id 0, the raw-event handler scans report bytes from the end down to index 2. Any byte in the modifier usage range `0xE0` through `0xE7` is converted into the corresponding bit in `data[0]`, and the original key-array byte is cleared. The function then reinjects the modified data through `hid_report_raw_event()` and returns 1 to consume the original raw event. Unknown report ids are logged and passed upstream.

## Dependencies

The driver depends on HID core, module/device infrastructure, and Primax ids from `hid-ids.h`. It relies on generic HID input processing after report rewriting.

## Integration Points

The integration point is the HID raw-event path before standard report parsing. After the rewrite, generic HID keyboard handling sees normal out-of-band modifier bits and remaining key strokes.

## Risks

The raw handler assumes report id 0 is keyboard input and that byte 0 is the modifier bitmap. It calls `hid_report_raw_event()` from inside `.raw_event`, so returning 1 is essential to avoid duplicate processing. Reports shorter than expected are naturally bounded by the loop, but descriptor variants may not match the assumed byte layout.

## Test and Build Signals

Runtime validation is pressing combinations such as Shift plus a normal key and observing correct modified key output rather than a literal modifier key in the rollover array. Unknown report ids should log but continue through HID core.

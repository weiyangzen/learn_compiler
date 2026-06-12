# Research: sources/linux/drivers/hid/hid-holtek-kbd.c

## Purpose
`hid-holtek-kbd.c` fixes Holtek-based keyboard descriptors that otherwise exceed HID usage limits and lack an LED output usage block. It also redirects LED output events from the patched interface to the boot keyboard interface.

## Important APIs/data structures
`holtek_kbd_rdesc_fixed[]` is a full replacement descriptor with reduced consumer usage maximums and an added LED output block. `holtek_kbd_report_fixup()` returns this descriptor for USB interface 1. `holtek_kbd_input_event()` locates USB interface 0, obtains its HID input device, and forwards LED events to the boot interface's input event handler.

## Control flow
Probe requires USB HID, parses and starts the device. For interface 1, report fixup replaces the descriptor before parsing. After successful start, probe walks the HID inputs on interface 1 and overrides each `input->event` callback with `holtek_kbd_input_event()`. LED events on the patched interface are then redirected to the boot HID input.

## Dependencies
The driver depends on HID and USB APIs, `hid_to_usb_dev()`, `usb_ifnum_to_if()`, input event callbacks, and `hid-ids.h` for Holtek alternate keyboard IDs.

## Integration points
It registers as `holtek_kbd` for `USB_VENDOR_ID_HOLTEK_ALT` and `USB_DEVICE_ID_HOLTEK_ALT_KEYBOARD`. The driver integrates with two USB interfaces of the same physical keyboard: interface 1 gets the descriptor replacement, and interface 0 receives LED events.

## Risks
The logic assumes interface 0 is present and has HID input devices; missing or reordered interfaces return errors from LED events. Overriding `input->event` replaces any previous callback on interface 1. The replacement descriptor is unconditional for interface 1, so unrelated firmware under the same ID would receive the fixed descriptor.

## Test/build signals
Build requires HID and USB support. Runtime validation includes successful parse despite the original huge consumer usage range, functional Caps/Num/Scroll lock LEDs through the boot interface, and no fixup on interface 0. Fault tests should cover absent boot interface, empty boot inputs, and LED event forwarding failures.

# Research: sources/linux/drivers/hid/hid-icade.c

## Purpose
`hid-icade.c` supports the ION iCade Bluetooth arcade controller. The hardware emits keyboard key down events for both button press and release symbols, so the driver translates those keyboard usages into gamepad button/direction press or release events.

## Important APIs/data structures
`struct icade_key` maps a HID keyboard usage to a target input key and a press bit. `icade_usage_table[]` maps usages for W/E, D/C, X/Z, A/Q, and button pairs to directions and `BTN_*` codes. `icade_find_translation()` bounds table lookup. `icade_event()` performs runtime translation, while `icade_input_mapping()` and `icade_input_mapped()` shape the exposed input capabilities.

## Control flow
During input mapping, keyboard-page usages with translations are mapped to gamepad keys and unknown keyboard usages are ignored. Other usages are ignored. Runtime event handling consumes fake key-up events, handles only key-down events, looks up the usage, and emits the translated press/release value to the input device.

## Dependencies
The driver depends on HID input callbacks, Linux input key/button codes, and `hid-ids.h` for ION iCade Bluetooth IDs.

## Integration points
The `icade` HID driver matches `HID_BLUETOOTH_DEVICE(USB_VENDOR_ID_ION, USB_DEVICE_ID_ICADE)`. Userspace sees gamepad-style key/button events instead of raw keyboard letter events.

## Risks
The translation table is fixed and supports usages only up to `ICADE_MAX_USAGE`. Unknown keyboard usages are deliberately suppressed, which is correct for the device but can hide unexpected firmware behavior. `icade_event()` emits input events without an explicit `input_sync()`, relying on the surrounding HID input processing.

## Test/build signals
Build requires HID and input support. Runtime validation includes each iCade press/release letter pair producing the expected direction/button value. Tests should include fake key-up suppression, unknown usage suppression, and capability bits for every translated gamepad key.

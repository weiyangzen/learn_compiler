# Research: sources/linux/include/linux/usb/input.h

## Purpose
Provides a small helper for translating a USB device descriptor into an input subsystem identity.

## Important APIs/Data Structures
`usb_to_input_id(const struct usb_device *dev, struct input_id *id)` fills `bustype`, `vendor`, `product`, and `version` from the USB device descriptor.

## Control Flow
Input-capable USB drivers call the inline helper while creating or registering an input device. It performs endian conversion from little-endian USB descriptor fields to CPU-native input IDs.

## Dependencies
Depends on `linux/usb.h`, `linux/input.h`, and byteorder helpers. It uses `BUS_USB` and `struct input_id` from the input subsystem.

## Integration Points
Integrates USB HID or non-HID input drivers with the input core’s device identification and modalias matching behavior.

## Risks
The helper only copies descriptor identity; drivers must still set capabilities, physical paths, names, and parent devices. Passing an uninitialized or partially enumerated USB device would propagate invalid descriptor values.

## Test/Build Signals
Build signal is inclusion by USB input drivers. Runtime signal is correct `/sys/class/input` ID values and userspace matching for vendor/product/version.

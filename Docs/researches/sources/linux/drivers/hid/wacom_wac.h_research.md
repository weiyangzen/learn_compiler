# Research: sources/linux/drivers/hid/wacom_wac.h

## Purpose
This header defines Wacom-specific constants and state structures used by the Wacom HID driver implementation. It centralizes packet lengths, report IDs, command IDs, device type flags, quirk flags, HID usage mappings, device-family enum values, and runtime state shared by parsing and input setup code.

## Important APIs/Data Structures
`struct wacom_features` describes one Wacom product or interface: name, coordinate/pressure/distance ranges, device family type, resolutions, numbered buttons, screen offsets, device type flags, physical sizes, fuzz values, quirks, touch capacity, paired vendor/product IDs, packet length, and optional HID type filtering. `struct wacom_shared` stores state shared across sibling interfaces, including stylus proximity, touch-down arbitration state, touch input pointer, pen/touch HID devices, mute-touch state, and shared type/touch capacity. `struct hid_data` accumulates HID-generic report state for pen, finger, pad, battery, sequence, and contact-count handling. `struct wacom_wac` is the main per-interface parser state with names, raw data buffer, tool IDs, serials, input devices, feature descriptor, shared state, FIFOs, Bluetooth flags, ring counters, mode state, and HID data.

## Control Flow
The header itself has no executable flow. Its macros drive control flow in `wacom_wac.c`: report ID and packet-length constants select packet decoders; `WACOM_BATTERY_USAGE`, `WACOM_PAD_FIELD`, `WACOM_PEN_FIELD`, `WACOM_FINGER_FIELD`, and `WACOM_DIRECT_DEVICE` classify HID usages and fields; device-family enum values select IRQ parsing and input capability setup paths.

## Dependencies
The header depends on Linux `types.h`, `hid.h`, and `kfifo.h`. Its structures also reference input and HID objects through forward-visible kernel types included by those headers.

## Integration Points
`wacom_wac.c` consumes nearly every definition here. Other Wacom driver files can use `struct wacom_wac`, `struct wacom_features`, and the HID/device constants to create input devices, coordinate shared pen/touch state, and match Wacom product IDs to feature tables.

## Risks
Many macros encode protocol-specific magic values; changing a report ID, usage mapping, packet length, or enum order can silently route packets to the wrong decoder. `struct wacom_features` uses many positional initializers in the C file, so inserting fields in the middle would be high risk. Shared touch/pen arbitration depends on `struct wacom_shared` fields being updated consistently by all interfaces.

## Test/Build Signals
Compile-time signals are successful inclusion by `wacom_wac.c` and any sibling Wacom source. Runtime validation appears indirectly: correct product feature selection, correct pen/touch/pad input device creation, battery reporting, touch arbitration, and HID-generic field classification all depend on definitions from this header.

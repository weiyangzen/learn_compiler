# Research: sources/linux/drivers/hid/hid-cougar.c

## Purpose

`hid-cougar.c` supports Cougar 500K and 700K gaming keyboards. It fixes an oversized mouse-interface usage count and translates special vendor-interface key packets into events on the normal keyboard input device, mapping G keys to F13 through F18 or space for G6 by default.

## Important APIs/Data Structures

- `cougar_mapping` maps device-specific key codes to Linux keycodes, with G6 dynamically mapped by `g6_is_space`.
- `struct cougar_shared` is reference-counted shared state for all HID interfaces of the same physical keyboard: list node, `kref`, enabled flag, keyboard HID device, and keyboard input device.
- `struct cougar` stores whether the current interface is the special vendor interface and points to shared data.
- `cougar_report_fixup()` clamps a descriptor usage count to `HID_MAX_USAGES - 1`.
- `cougar_raw_event()` converts vendor packets into `EV_KEY` events on the shared keyboard input device.

## Control Flow

Probe allocates per-interface state, parses reports, chooses either `HID_CONNECT_HIDRAW` for the vendor usage interface or default HID connections for normal interfaces, starts hardware, binds shared data for interfaces with the same physical path, and records the keyboard input device when probing the keyboard collection. For the vendor interface, it initializes the G6 mapping and opens HID hardware to receive packets. Raw events from the vendor interface validate shared input availability, map known special key codes to configured Linux keycodes, emit key events, and consume the raw packet. Remove disables shared input processing, closes the vendor interface if needed, and stops hardware. A module parameter callback updates the G6 mapping live.

## Dependencies

The driver depends on HID core, input event reporting, list/kref/mutex infrastructure, devm actions, module parameters, and `hid-ids.h`. It uses `hid_compare_device_paths()` from HID core to group interfaces belonging to the same physical USB device.

## Integration Points

The HID table matches Solid Year Cougar 500K and 700K product IDs. The driver integrates multiple HID interfaces from one keyboard: the normal keyboard interface supplies the input device, while the vendor interface supplies special-key reports. It exposes the vendor interface through hidraw and sends translated keys into hid-input.

## Risks

Shared state depends on physical-path comparison and reference counting; malformed or missing `phys` strings would prevent interface pairing. The raw-event path indexes fixed data bytes without size validation, so it assumes the vendor reports are at least three bytes. The shared `enabled` flag is not locked in raw-event and remove paths, so it relies on HID core event/remove serialization. Unknown special keys are warned only on press to reduce log noise.

## Test/Build Signals

The module registers with `module_hid_driver(cougar_driver)` and exports a HID table. Runtime validation should cover keyboard and vendor-interface pairing, G1 through G6 mapping, live `g6_is_space` parameter updates, descriptor clamping on affected interfaces, hidraw exposure for the vendor interface, unknown-key warnings, and safe removal of either interface.

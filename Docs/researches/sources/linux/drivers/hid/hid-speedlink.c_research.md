# Research: sources/linux/drivers/hid/hid-speedlink.c

## Purpose

`hid-speedlink.c` handles the Speedlink Vicious and Divine Cezanne USB mouse quirk. It suppresses bogus relative motion events that cause jumpy cursor movement and ignores nonexistent keyboard LEDs exposed by the device's second endpoint.

## Important APIs/Data Structures

- `speedlink_devices[]` binds to the X-Tensions Speedlink VAD Cezanne USB ID.
- `speedlink_input_mapping()` rejects LED usages by returning `-1`.
- `speedlink_event()` filters relative X/Y input events with invalid large values or zero-distance noise.
- `speedlink_grabbed_usages[]` limits event interception to `HID_GD_X` and `HID_GD_Y` relative events.
- `speedlink_driver` registers input mapping and event callbacks.

## Control Flow

During input mapping, any HID LED usage is ignored because the mouse's second keyboard-like endpoint advertises LEDs that do not exist. During event processing, the driver sees only relative X/Y usages listed in `speedlink_grabbed_usages[]`. It consumes events with absolute value at least 256, which are considered bogus jump sources, and consumes zero values that are useless distance events often sent around button clicks. Other values pass through to normal input handling.

## Dependencies

The file depends on HID core, Linux input usage constants, and IDs from `hid-ids.h`.

## Integration Points

The driver is a narrow evdev cleanup layer over generic HID mouse handling. It integrates with HID input mapping to remove LED capabilities and with the HID event hook to filter movement events before they reach the input device.

## Risks

The motion filter assumes legitimate relative motion values should never reach magnitude 256 or greater for this device. If future hardware reports high-resolution deltas differently under the same ID, valid motion could be dropped. The zero-value filter is harmless for cursor movement but still consumes events that could theoretically have diagnostic value.

## Test/Build Signals

Build signals include successful registration of the `speedlink` HID driver. Runtime signals include no keyboard LED controls for the mouse endpoint, ordinary small X/Y deltas moving the cursor, bogus large deltas not causing jumps, and zero-distance reports being consumed without affecting button events.

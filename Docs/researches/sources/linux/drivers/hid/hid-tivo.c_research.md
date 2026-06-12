# Research: sources/linux/drivers/hid/hid-tivo.c

## Purpose
Provides corrected input mappings for TiVo Slide remotes whose vendor and consumer usages should become Linux media/TV/keypad keys instead of generic or misleading defaults.

## Important APIs/Data Structures
- `HID_UP_TIVOVENDOR`: TiVo vendor usage page mask.
- `tivo_input_mapping()`: maps selected TiVo vendor usages and selected consumer usages to Linux `KEY_*` codes.
- `tivo_devices[]`: matches TiVo Slide Bluetooth, USB Slide, and Slide Pro IDs.
- `tivo_driver`: HID driver using only the `.input_mapping` callback.

## Control Flow
When HID input mapping sees a usage on the TiVo vendor page, the function maps TiVo, Live TV, thumbs down, and thumbs up buttons. On the consumer page it remaps Enter/Last to `KEY_ENTER` and Info to `KEY_INFO`. Matched usages return `1` to suppress generic mapping; unknown usages return `0` so HID core can handle them normally.

## Dependencies
- HID input mapping helpers, especially `hid_map_usage_clear()`.
- Linux input event key codes.
- TiVo VID/PID constants from `hid-ids.h`.

## Integration Points
- Hooks into HID core as an input mapping override for the matched TiVo remote devices.
- Leaves all unrecognized usage pages/usages to standard `hid-input.c` mapping.
- Handles both Bluetooth and USB transport matches through the HID device table.

## Risks
- Mappings are hard-coded to observed remote usages; firmware variants with different usage IDs will fall back to generic behavior.
- Some choices, such as thumbs buttons mapped to keypad plus/minus, are compatibility policy decisions rather than semantic one-to-one mappings.
- No probe callback means there is no device-specific validation beyond the HID ID table.

## Test/Build Signals
- Compile-time validation checks HID/input symbols and device IDs.
- Runtime validation is via evtest/libinput observation that TiVo-specific buttons emit the intended `KEY_*` codes.

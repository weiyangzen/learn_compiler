# Research: sources/linux/drivers/hid/hid-topseed.c

## Purpose
Maps vendor-page usages from TopSeed-style Cyberlink/MCE remotes and related devices to meaningful Linux media, colored, TV, radio, camera, and navigation keys.

## Important APIs/Data Structures
- `ts_input_mapping()`: vendor usage mapping callback for `HID_UP_LOGIVENDOR`.
- `ts_map_key_clear`: helper macro wrapping `hid_map_usage_clear()` for `EV_KEY`.
- `ts_devices[]`: supports TopSeed, BTC/Emprex, TopSeed2 RF combo, Chicony wireless, and a Chicony Bluetooth Toshiba remote.

## Control Flow
The callback ignores non-Logitech-vendor-page usages. For recognized usage IDs it assigns a specific Linux `KEY_*` code and returns `1`; unknown vendor usages return `0` so the generic mapper can continue.

## Dependencies
- HID input mapping core and `hid_map_usage_clear()`.
- Linux input key code definitions.
- Device IDs from `hid-ids.h`.

## Integration Points
- Provides per-device key semantics while relying on generic HID for all standard usages.
- Shares lineage and behavior with other remote-control HID remappers in this directory.

## Risks
- The usage-to-key table encodes historical remote layouts and may not match every device listed in the ID table.
- Duplicate mapping of different usages to `KEY_TEXT` may be intentional compatibility behavior but can hide distinct physical buttons.
- No probe-time validation or descriptor fixup exists.

## Test/Build Signals
- Build validates HID/input symbols and all device ID constants.
- Runtime validation is checking emitted key codes for each remote button with input-event tools.

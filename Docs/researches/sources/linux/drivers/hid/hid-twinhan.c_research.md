# Research: sources/linux/drivers/hid/hid-twinhan.c

## Purpose
Maps the TwinHan IR remote's keyboard-page usages to media-center key codes and suppresses modifier usages that the remote uses as components of multi-key reports.

## Important APIs/Data Structures
- `twinhan_input_mapping()`: mapping callback for `HID_UP_KEYBOARD` usages.
- `th_map_key_clear`: maps a usage to an `EV_KEY` code and clears the original mapping.
- `twinhan_devices[]`: matches the TwinHan IR remote USB ID.

## Control Flow
The callback ignores non-keyboard-page usages. It maps specific usage IDs to text, restart, EPG, playback, numeric, channel, volume, and power keys. Modifier usages `0x0e0` through `0x0e7` and unknown usages return `-1`, preventing unwanted extra keys and repeated modifier releases from reaching input.

## Dependencies
- HID input mapping infrastructure.
- Linux media-center input key codes.
- TwinHan VID/PID constants from `hid-ids.h`.

## Integration Points
- Replaces generic keyboard semantics with remote-control semantics for one USB remote.
- The negative return path is part of the integration, intentionally blocking generic mapping for modifier fragments used in composite button reports.

## Risks
- Returning `-1` for all unknown keyboard usages can suppress future buttons if a variant adds keys.
- Power and volume comments document multi-key compositions; if firmware changes those combinations, suppression may break real modifier input.
- No descriptor fixup or probe validation is performed.

## Test/Build Signals
- Build validates the HID driver and input code usage.
- Runtime validation should verify every physical remote key and confirm no spurious modifier events appear.

# Research: sources/linux/drivers/hid/hid-gfrm.c

## Purpose
`hid-gfrm.c` supports Google Fiber TV Box remote controls, especially GFRM100 and GFRM200 Bluetooth remotes. It remaps selected consumer usages, synthesizes Search key events for GFRM100, ignores audio payload reports, and enables software autorepeat.

## Important APIs/data structures
The driver encodes device type in `hid_set_drvdata()` using `GFRM100` or `GFRM200`. `gfrm_input_mapping()` maps GFRM100 consumer usages `0x04` and `0x41` to `KEY_INFO` and `KEY_OK`. `gfrm_raw_event()` handles report ID `0xF7` and converts GFRM100 Search down/up states into short synthetic HID input reports. `gfrm_input_configured()` enables repeat timing on the input device.

## Control flow
Probe stores `id->driver_data`, parses HID, manually registers the undocumented GFRM100 Search report ID, then starts HID. Input mapping runs during parse/start and adjusts consumer keys. At runtime, `.raw_event` intercepts GFRM100 Search reports; down and up states are fed back through `hid_report_raw_event()`, audio data is ignored, and handled reports return `-1` to stop normal processing.

## Dependencies
The file depends on HID core report registration/raw-event APIs, input key mapping and autorepeat APIs, and `hid-ids.h` for Bluetooth device matching macros and IDs.

## Integration points
The driver registers as `gfrm` with Bluetooth ID matches for GFRM100 and GFRM200. It integrates with the input layer by remapping usages, generating `KEY_SEARCH`, and enabling key repeat.

## Risks
The GFRM100 Search path assumes a fixed undocumented report format; malformed sizes below two bytes are ignored, but other unexpected states are silently dropped. Returning `-1` after synthetic handling is important to avoid duplicate or invalid input. Manual report registration failure prevents probe for GFRM100.

## Test/build signals
Build depends on HID and input support. Runtime checks include `KEY_INFO`, `KEY_OK`, and `KEY_SEARCH` events from a GFRM100, no input from audio-data reports, and autorepeat timing of 400 ms delay and 100 ms period. GFRM200 should bind without the Search-report special path.

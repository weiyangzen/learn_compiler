# Research: sources/linux/drivers/hid/hid-zydacron.c

## Purpose
This file supports the Zydacron remote control by fixing invalid descriptor usages, mapping selected consumer usages to Linux keys, and manually synthesizing key release/press events for reports that need special handling.

## Important APIs/Data Structures
- `struct zc_device` stores the input endpoint pointer and up to four last pressed keys for manual release handling.
- `zc_report_fixup()` patches three descriptor byte pairs from invalid `0xffbc` style usages to the consumer page `0x000c`.
- `zc_input_mapping()` maps remote-specific consumer usages to keys such as mode, screen, info, radio, PVR, TV, audio, aux, video, DVD, menu, and text.
- `zc_raw_event()` consumes report IDs 0x02 and 0x03 to emit key releases and new presses based on `data[1]`.

## Control Flow
Probe allocates per-device state, stores it as HID driver data, parses the descriptor, and starts HID hardware. Before parsing, descriptor fixup patches known invalid offsets when the descriptor is large enough and contains the expected bad values. During input mapping, selected consumer usages are remapped and the `input_ep81` pointer is captured. During raw events, the driver releases any remembered keys, maps the current report byte to a key/index pair for reports 0x02 or 0x03, emits a press, remembers it, and returns `1` to consume the raw event.

## Dependencies
- Includes HID, device, module headers, and `hid-ids.h`.
- Uses the Linux input device created by HID input mapping.
- Depends on fixed descriptor offsets and report IDs specific to the Zydacron remote.

## Integration Points
- Integrates at three HID layers: descriptor fixup, input usage mapping, and raw event filtering.
- Converts vendor/consumer report bytes into standard input key events for media-center style userspace.

## Risks
- Descriptor patch offsets are hard-coded; different firmware descriptors may not match and therefore remain broken.
- `input_ep81` is assigned during input mapping; raw events before mapping would not have a valid endpoint pointer, though normal HID setup should map first.
- Manual release of all remembered keys on each event assumes the remote reports momentary events rather than key state bitmaps.

## Test/Build Signals
- Build signal: descriptor fixup, input mapping, and raw-event callback signatures must match the HID core.
- Runtime signal: probe should log descriptor fixup on affected descriptors and expose mapped remote-control keys.
- Behavioral signal: pressing mode/screen/info/radio report buttons should generate press then release events without stuck keys.

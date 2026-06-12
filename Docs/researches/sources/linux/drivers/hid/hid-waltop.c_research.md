# Research: sources/linux/drivers/hid/hid-waltop.c

## Purpose
This file implements HID quirks for Waltop tablets whose advertised report descriptors do not describe usable Linux input devices. It replaces known bad descriptors with fixed digitizer, mouse-wheel, and consumer-control descriptors, and it adjusts selected raw pen reports before normal HID input processing sees them.

## Important APIs/Data Structures
- Fixed report descriptor arrays cover Slim Tablet 5.8 inch, Slim Tablet 12.1 inch, Q Pad, PID 0038, Media Tablet 10.6 inch, Media Tablet 14.1 inch, and Sirius Battery Free Tablet variants.
- Per-device original descriptor-size constants gate descriptor replacement so the driver only swaps descriptors for the expected firmware layout.
- `waltop_report_fixup()` is the HID `.report_fixup` callback and returns the fixed descriptor for matched product IDs.
- `waltop_raw_event()` is the HID `.raw_event` callback and mutates report ID 16 pen input packets for pressure and tilt corrections.
- `waltop_devices[]` and `waltop_driver` bind the callbacks to the supported Waltop USB IDs.

## Control Flow
Probe is handled by the generic HID driver framework through `module_hid_driver()`. When a supported tablet is parsed, the HID core invokes `waltop_report_fixup()`, which switches on `hdev->product`, checks the descriptor length, and substitutes the matching static descriptor. During runtime input delivery, `waltop_raw_event()` checks for pen input report ID 16. It zeros pressure when barrel-button states are active, then applies Sirius-specific tilt translation from device units to signed radian-scaled values with Y direction reversed to match HID expectations.

## Dependencies
- Includes core HID and module headers plus `hid-ids.h` for Waltop vendor and product IDs.
- Relies on HID core descriptor fixup and raw-event callback ordering.
- Uses HID input report IDs and byte layout assumptions embedded in the fixed descriptors.

## Integration Points
- Integrates with the HID parser by replacing descriptors before input mappings are built.
- Integrates with Linux input digitizer userspace by exposing standard pen axes, pressure, tilt, wheel, pan, volume, mute, zoom, and media usages instead of the broken device descriptors.
- The raw-event pressure and tilt changes are visible to downstream HID input handling without defining a custom input device.

## Risks
- Descriptor replacement is keyed only by product ID plus descriptor size; a firmware revision with the same size but different packet layout could be misparsed.
- `waltop_raw_event()` directly edits report bytes, so byte-offset mistakes would silently corrupt pen pressure or tilt.
- The pressure suppression rule drops data whenever barrel buttons are pressed, trading correctness for avoiding unreliable pressure values.

## Test/Build Signals
- Build signal: successful compilation depends on the Waltop IDs and HID callback signatures matching the HID core.
- Runtime signal: supported tablets should parse without HID descriptor errors and expose usable digitizer/input capabilities.
- Behavioral signal: report ID 16 packets with barrel buttons should produce zero pressure; Sirius tilt should clamp to the 60-degree userspace range and invert Y tilt.

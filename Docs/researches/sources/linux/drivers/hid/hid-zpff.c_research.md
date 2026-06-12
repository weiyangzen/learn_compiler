# Research: sources/linux/drivers/hid/hid-zpff.c

## Purpose
This file adds force-feedback support for Zeroplus-based HID controllers. It starts the generic HID device without generic FF connection, validates the expected output report fields, and registers a memless rumble handler that writes motor magnitudes into the output report.

## Important APIs/Data Structures
- `struct zpff_device` stores the validated output `hid_report`.
- `zpff_play()` converts `FF_RUMBLE` strong and weak magnitudes to 7-bit left/right values and sends the output report.
- `zpff_init()` validates four output report fields, creates the memless FF device, initializes the report, and sends a zeroed startup report.
- `zp_probe()` parses HID, starts hardware with `HID_CONNECT_DEFAULT & ~HID_CONNECT_FF`, and calls `zpff_init()` when force-feedback support is enabled.

## Control Flow
Probe parses the device descriptor and starts hardware while suppressing generic force-feedback binding. If `CONFIG_ZEROPLUS_FF` is enabled, `zpff_init()` locates the first input device, validates output report fields 0 through 3, allocates FF state, sets `FF_RUMBLE`, and registers `zpff_play()` through `input_ff_create_memless()`. Runtime rumble effects scale 16-bit magnitudes to 0x00-0x7f, write fields 2 and 3, and send a SET_REPORT request.

## Dependencies
- Uses HID, input force-feedback, slab allocation, and module APIs plus Zeroplus IDs from `hid-ids.h`.
- The FF implementation is compiled only under `CONFIG_ZEROPLUS_FF`; otherwise initialization is a no-op.

## Integration Points
- Binds two Zeroplus USB product IDs.
- Integrates with Linux input force feedback through a memless rumble device on the first HID input.
- Uses HID output reports rather than raw vendor control paths.

## Risks
- The driver assumes a specific output report layout and field ordering; unsupported Zeroplus variants could validate enough fields but drive motors incorrectly.
- The comment notes the left/right order is based on observed XFX Executioner behavior rather than the datasheet, so other devices may be reversed.
- `zp_probe()` ignores the return value of `zpff_init()`, so the HID device can still bind without force feedback if FF setup fails.

## Test/Build Signals
- Build signal: with `CONFIG_ZEROPLUS_FF`, the file must compile against HID output-report validation and input FF APIs; without it, the stub must compile.
- Runtime signal: supported devices should expose `FF_RUMBLE` and send an initial zeroed SET_REPORT.
- Behavioral signal: rumble effects should produce scaled left/right report values and `hid_hw_request(..., HID_REQ_SET_REPORT)`.

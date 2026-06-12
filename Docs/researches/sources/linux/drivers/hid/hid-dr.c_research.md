# Research: sources/linux/drivers/hid/hid-dr.c

## Purpose
This driver handles DragonRise game controllers. It fixes a broken report descriptor for product `0x0011`, restores older axis mapping behavior for reused generic desktop usages, and optionally provides rumble force feedback for product `0x0006` when `CONFIG_DRAGONRISE_FF` is enabled.

## Important APIs/Data Structures
- `struct drff_device` stores the HID output report used to drive rumble.
- `drff_play()` converts Linux rumble magnitudes from 16-bit values to 8-bit device values and writes DragonRise-specific output report bytes.
- `drff_init()` locates the first input device and first output report, validates report structure, creates a memless force-feedback device, initializes report bytes, and sends a stop command.
- `pid0011_rdesc_fixed[]` is the replacement descriptor for the broken product `0x0011`.
- `dr_report_fixup()` replaces the original descriptor when the product and descriptor size match.
- `dr_input_mapping()` maps reused generic desktop axes to ABS or REL events based on the field's relative flag.

## Control Flow
`dr_probe()` parses the HID descriptor, starts hardware with default connections but without generic HID force-feedback connection, and then initializes DragonRise-specific force feedback for product `0x0006`. If force-feedback setup fails, it stops HID hardware and returns the error.

For product `0x0011`, `dr_report_fixup()` runs during parsing and swaps the malformed 101-byte descriptor for `pid0011_rdesc_fixed[]`, exposing a sane joystick descriptor with constant padding, X/Y axes, and ten buttons. During mapping, `dr_input_mapping()` handles generic desktop X/Y/Z/Rx/Ry/Rz usages directly to preserve the old hid-input behavior for devices that reuse usages.

When userspace plays rumble, `drff_play()` writes a start-style report for nonzero magnitudes, avoiding weak value `0x0a` because it was observed to misdrive strong rumble, then writes the active or stop report through `hid_hw_request()`.

## Dependencies
- Linux HID and input cores for report parsing, output reports, input devices, axis mapping, and memless force feedback.
- `CONFIG_DRAGONRISE_FF` controls whether rumble support compiles; otherwise `drff_init()` is a no-op.
- `hid-ids.h` for the DragonRise vendor ID.
- USB HID output report layouts specific to DragonRise controllers.

## Integration Points
- Registers HID driver `dragonrise` for DragonRise products `0x0006` and `0x0011`.
- Integrates with the input force-feedback subsystem through `input_ff_create_memless()`.
- Overrides descriptor parsing for product `0x0011` through `report_fixup`.
- Overrides selected input mappings through `input_mapping`.

## Risks
- Force-feedback initialization assumes the first input and first output report are the rumble-capable endpoints and that field zero has at least seven values.
- `drff_play()` writes hard-coded report indexes and command bytes; firmware variants may require different layouts.
- The product `0x0011` fix depends on the original descriptor size exactly matching `PID0011_RDESC_ORIG_SIZE`.
- The axis remapping deliberately permits repeated generic desktop usages to map unpredictably in the old style; this preserves compatibility but can be surprising.
- If `CONFIG_DRAGONRISE_FF` is disabled, product `0x0006` still binds but exposes no driver-specific rumble setup.

## Test/Build Signals
- Build should be checked with `CONFIG_DRAGONRISE_FF=y` and unset, since both code paths must compile.
- Product `0x0011` validation should inspect evdev capabilities for expected axes and buttons after descriptor replacement.
- Product `0x0006` validation should confirm probe succeeds, `FF_RUMBLE` is advertised, start/stop rumble reports reach the device, and failure paths stop HID hardware cleanly.
- Axis mapping tests should cover absolute and relative fields for X/Y/Z/Rx/Ry/Rz usages.

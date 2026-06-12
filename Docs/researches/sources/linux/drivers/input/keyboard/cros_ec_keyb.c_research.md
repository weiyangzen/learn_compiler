# Research: sources/linux/drivers/input/keyboard/cros_ec_keyb.c

## Purpose
This platform driver handles ChromeOS Embedded Controller keyboard events. It registers matrix keyboard input, optional non-matrix buttons/switches, Fn-layer handling, ghost filtering, Vivaldi function-row metadata, sysrq events, and resume-time switch re-querying.

## Important APIs/Data Structures
- `struct cros_ec_keyb`: per-device state holding EC pointer, device, matrix input, buttons/switches input, dimensions, old matrix state, valid-key masks, notifier, Fn-map state, ghost filter flag, and Vivaldi data.
- `struct cros_ec_bs_map`: maps EC MKBP button/switch bits to Linux EV_KEY/EV_SW codes with optional inversion.
- `cros_ec_keyb_info()`: wrapper for `EC_CMD_MKBP_INFO` to query supported/current button and switch masks.
- Matrix helpers build a double-height keymap so normal rows and Fn remap rows share one input device.

## Control Flow
Probe waits until the parent EC is registered, allocates state, registers the matrix device unless the match data requests buttons/switches only, registers non-matrix buttons/switches if supported, attaches a notifier to the EC event chain, and enables wakeup.

The notifier `cros_ec_keyb_work()` dispatches EC MKBP events. Matrix events are length-checked, optionally ghost-filtered, diffed against `old_kb_state`, and converted into key press/release events. Button/switch events are decoded from EC bitmasks and reported on the secondary input device. Sysrq events call `handle_sysrq()`. Resume re-queries current switches so persistent switch state is not lost.

## Dependencies
- ChromeOS EC platform data/protocol headers, EC event notifier, EC command transport, matrix-keypad helpers, input core, sysrq, ACPI/OF matching, and Vivaldi function-row helper.
- OF compatibles `google,cros-ec-keyb` and `google,cros-ec-keyb-switches`; ACPI ID `GOOG0007`.

## Integration Points
- Registers platform driver `cros-ec-keyb`.
- Uses parent `struct cros_ec_device` event data and notifier chain.
- Creates `cros_ec` matrix input (`input0`) and optional `cros_ec_buttons` input (`input1`).
- Exposes `function_row_physmap` sysfs attribute when firmware provides function-row metadata.

## Risks
- Ghost filtering currently drops the entire matrix state if any ghost combination is detected, potentially ignoring unrelated key changes.
- EC event size must equal the matrix column count; mismatches discard events.
- Fn-layer release logic depends on the input device key bitmap to decide whether to release normal or remapped codes.
- Button/switch registration can be optional; configurations that expect buttons/switches fail if EC reports none.

## Test/Build Signals
- Build needs ChromeOS EC command headers/protocol, input matrix helpers, notifier support, and optional ACPI/OF.
- Runtime signals include successful EC notifier registration, matrix key diff events, no unexpected matrix events when matrix registration is disabled, correct switch state after resume, and visibility of `function_row_physmap` only when populated.

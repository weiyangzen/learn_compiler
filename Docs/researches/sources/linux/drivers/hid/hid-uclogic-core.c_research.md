# Research: sources/linux/drivers/hid/hid-uclogic-core.c

## Purpose
Main HID driver for UC-Logic/Huion/UGEE/XP-PEN tablet devices that need descriptor replacement, parameter probing, input-device naming, pen/frame raw report rewriting, and invalid-interface suppression.

## Important APIs/Data Structures
- `struct uclogic_drvdata`: driver state containing discovered `uclogic_params`, replacement descriptor, pen input, in-range timer, rotary encoder state, and quirks.
- `uclogic_report_fixup()`: supplies generated replacement descriptors from params.
- `uclogic_input_mapping()`: remaps keypad buttons and suppresses invalid pen usages.
- `uclogic_input_configured()`: records the pen input, applies pad suffixes, and adjusts touch ring event bits.
- `uclogic_raw_event_pen()` and `uclogic_raw_event_frame()`: mutate raw reports for in-range, high-resolution coordinate fragments, tilt, device IDs, touch rings, rotary encoders, and bitmap dials.
- `uclogic_exec_event_hook()`: matches raw events against params-provided hook list and schedules work.

## Control Flow
`uclogic_probe()` requires USB, forces multi-input and HID input, allocates driver data, initializes timer/quirks, calls `uclogic_params_init()`, ignores interfaces marked invalid, builds a concatenated replacement descriptor through `uclogic_params_get_desc()`, then parses and starts HID. Raw input reports first run event hooks; matching events are consumed. Pen reports can be rewritten as subreport IDs and then adjusted for pen quirks, while frame reports are transformed according to the matching frame params. Remove deletes the timer, stops hardware, frees the generated descriptor, and cleans params. Resume re-runs parameter initialization to re-enable hardware mode without replacing active params.

## Dependencies
- UC-Logic parameter and descriptor helpers from `hid-uclogic-params.h`.
- HID core callbacks: probe/remove/report_fixup/raw_event/input_mapping/input_configured/resume.
- Linux timer and input subsystems.
- USB-backed HID only.

## Integration Points
- Device table covers many UC-Logic, Huion, UGTizer, UGEE, Trust, and XP-PEN devices, with per-ID quirk bits for mouse-frame and battery behavior.
- The params layer determines descriptor pieces and per-report rewrite rules; the core layer applies them during HID parse and event delivery.
- Uses `HID_QUIRK_MULTI_INPUT` so pen, pad, mouse, keyboard, battery, and other logical reports can become separate input nodes.

## Risks
- Raw report mutations are offset-sensitive and depend on descriptor templates staying synchronized with params.
- In-range emulation uses a timer and saved input pointer; removal must delete the timer before freeing resources.
- Event hooks schedule asynchronous work and require careful cleanup through params cleanup.
- Invalid-interface decisions suppress whole HID interfaces; incorrect params probing can hide useful input or allow noisy reports.

## Test/Build Signals
- Build validates the HID callback set and included UC-Logic helper APIs.
- `CONFIG_HID_KUNIT_TEST` includes `hid-uclogic-core-test.c` for event hook matching.
- Runtime signals include parameter debug dumps, invalid-interface info messages, and HID parse/start failures.

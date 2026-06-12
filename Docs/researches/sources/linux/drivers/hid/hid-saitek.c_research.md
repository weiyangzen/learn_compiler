# Research: sources/linux/drivers/hid/hid-saitek.c

## Purpose

`hid-saitek.c` handles quirks for selected Saitek/Mad Catz devices. It fixes the PS1000 gamepad report descriptor and normalizes mode-button behavior on R.A.T. and M.M.O. gaming mice whose mode indicators otherwise look like permanently pressed buttons without release events.

## Important APIs/Data Structures

- `SAITEK_FIX_PS1000`, `SAITEK_RELEASE_MODE_RAT7`, and `SAITEK_RELEASE_MODE_MMO7` are quirk bits stored in `id->driver_data`.
- `struct saitek_sc` stores the quirk mask and the last observed mouse mode.
- `saitek_report_fixup()` patches the PS1000 descriptor in place when the expected size and bytes match.
- `saitek_raw_event()` rewrites incoming mouse reports by clearing mode bits and synthesizing a single mode-button bit only when mode changes.
- `saitek_event()` consumes the synthesized press and immediately emits the missing release through the input layer.
- `saitek_devices[]` binds the driver to PS1000, R.A.T.5/7/9, and M.M.O.7 USB IDs.

## Control Flow

Probe allocates per-device state, stores the quirk mask, parses the HID descriptor, and starts the hardware with default connections. During parsing, `saitek_report_fixup()` only changes the PS1000 descriptor if it exactly matches known broken offsets: it replaces a nonexistent axis with a no-op logical-minimum item and clears constant bits on button and d-pad input fields. During input, `saitek_raw_event()` decodes the active mouse mode from specific report bits, clears those raw bits, and when the mode changed injects one button bit into the report. The HID input event callback then converts that press into a press-plus-release pair and returns handled.

## Dependencies

The driver depends on HID core parsing, raw-event, and input event hooks. Device IDs come from `hid-ids.h`. It uses standard input key reporting through `input_report_key()` after HID has mapped the relevant mouse button usage.

## Integration Points

The HID driver table registers `.probe`, `.report_fixup`, `.raw_event`, and `.event` callbacks. It integrates before HID report parsing for descriptor repair, before normal input processing for raw mode-bit rewriting, and after HID usage translation for synthesizing release events. User-visible behavior appears through ordinary evdev devices.

## Risks

Descriptor repair is offset-sensitive and guarded by exact size/byte checks; new firmware variants may remain broken if offsets differ. Mode handling stores a single last mode per HID device, so incorrect report sizes or unexpected bit layouts can suppress or misreport mode transitions. `saitek_event()` identifies the synthesized button by offset from `BTN_MOUSE`, which depends on the descriptor mapping staying consistent with the raw-event rewrite.

## Test/Build Signals

Build signals include successful registration of the `saitek` HID driver and the HID device table. Runtime signals include PS1000 axes/buttons/d-pad appearing without descriptor parse errors, R.A.T. and M.M.O. mode changes producing one short button event instead of stuck buttons, and no extra events when reports repeat the current mode.

# Research: sources/linux/drivers/hid/usbhid/hid-pidff.c

## Purpose
`hid-pidff.c` implements Linux input force-feedback support for USB HID Physical Interface Device (PID) compliant devices. It discovers PID output and feature reports, maps HID PID usages into internal report/field tables, exposes supported force-feedback capabilities on the input device, and translates Linux `struct ff_effect` uploads, playback, gain, autocenter, and erase requests into HID `SET_REPORT`/`GET_REPORT` traffic.

## Important APIs/data structures
- Public entry points are `hid_pidff_init_with_quirks(struct hid_device *hid, u32 initial_quirks)` and the compatibility wrapper `hid_pidff_init(struct hid_device *hid)`, both exported through `EXPORT_SYMBOL_GPL`/the paired header.
- `struct pidff_device` is the central runtime object. It stores the owning `hid_device`, discovered `hid_report *reports[]`, per-report `struct pidff_usage` bindings, effect slot state, special HID fields, lookup ids for control/effect/status arrays, active quirks, `effect_count`, and detected axis count.
- `struct pidff_usage` binds one logical PID usage to a `hid_field` and one `s32 *value` cell inside the report buffer.
- `struct pidff_effect` records the device PID block id associated with an input force-feedback slot plus cached infinite-duration and loop-count state.
- Static usage tables (`pidff_reports`, `pidff_set_effect`, `pidff_set_condition`, `pidff_effect_types`, and related arrays) encode the HID PID usage ids used to bind reports and translate effect/control/status values.
- Input force-feedback callbacks installed on `dev->ff` are `pidff_upload_effect`, `pidff_erase_effect`, `pidff_set_gain`, `pidff_set_autocenter`, and `pidff_playback`.

## Control flow
- Initialization starts in `hid_pidff_init_with_quirks`. It rejects devices with no output reports, allocates `struct pidff_device`, starts HID I/O, finds output and feature reports, validates required reports, initializes fields, fetches pool information, sets global gain, probes autocenter support, creates the input FF device, and installs callback methods.
- Report discovery is split between `pidff_find_reports`, which scans HID report lists by logical usage and fallback collection usage, and `pidff_reports_ok`, which requires the first eight core PID reports.
- Field binding goes through `pidff_init_fields`, using `pidff_find_fields` for ordinary usage/value fields and `pidff_find_special_fields` for array-like fields such as effect type, direction, device control, block-load status, and effect operation. Optional missing fields set quirks rather than failing.
- Effect upload in `pidff_upload_effect` translates the Linux effect type to a PID type id, resets the device when uploading the first effect, requests a PID block through `pidff_request_effect_upload`, remembers the returned block id, and sends only the changed report families for set-effect, constant, periodic, ramp, envelope, or condition parameters.
- Playback uses `pidff_playback`, which avoids re-sending unchanged infinite-loop playback state, then `pidff_playback_pid` writes effect-operation status and loop count.
- Erase uses `pidff_erase_effect` to wait for queued HID traffic, stop the effect, send block-free, and decrement `effect_count`.
- Autocenter support is inferred by temporarily uploading an effect in `pidff_check_autocenter`; runtime autocenter uses a built-in/minimum PID block through `pidff_autocenter`.

## Dependencies
- Depends on Linux HID internals (`struct hid_device`, `struct hid_report`, `struct hid_field`, report enums, `hid_hw_request`, `hid_hw_wait`, `hid_device_io_start/stop`) and the input force-feedback API (`struct ff_effect`, `input_ff_create`, `ffbit`, `struct ff_device` callbacks).
- Uses generic kernel helpers for allocation, clamping, division, min/max, and logging.
- Includes `hid-pidff.h` for exported declarations and quirk bits.

## Integration points
- HID transport drivers or HID device-specific drivers can call `hid_pidff_init` or `hid_pidff_init_with_quirks` after HID parsing and input device creation to attach PID force-feedback support.
- The Linux input subsystem invokes the installed FF callbacks when userspace uploads, starts, stops, erases, or adjusts effects through evdev force-feedback ioctls.
- Device-specific quirk bits from `hid-pidff.h` alter descriptor assumptions, missing-field tolerance, periodic waveform selection, conditional direction handling, and device-control strictness.
- HID reports are sent directly over the device's normal HID control path via `hid_hw_request`; this code does not own USB URBs directly.

## Risks
- The driver relies on correct HID descriptor interpretation. Incorrect report usage, logical minimum, report count, or collection layout can cause initialization failure or writes to the wrong HID value cell.
- `pidff_set_effect_direction` currently forces `direction_enable` to one and contains inactive fallback code for per-axis direction, so future API changes could expose an untested path.
- Some optional-field autodetection mutates the quirk mask based on missing usages. Devices with malformed descriptors can be accepted with degraded behavior instead of failing early.
- Timing and firmware behavior are fragile around `pidff_request_effect_upload`, pool fetching, reset, and autocenter probing; the code uses retries and duplicated reset but still depends on device responses.
- The maximum effect count is capped to `PID_EFFECTS_MAX`; devices with larger pools are intentionally limited.
- Error handling frees `pidff` on init failure, but after successful `input_ff_create`, lifetime is tied to input FF private data and the input/HID teardown path outside this file.

## Test/build signals
- Build coverage requires `CONFIG_HID_PID`/force-feedback capable HID paths and successful compilation with `hid-pidff.h`.
- Runtime success logs include PID report discovery, active quirks, pool information, and the final force-feedback info message.
- Useful tests include connecting a PID-compliant wheel/joystick, verifying exposed `ffbit` capabilities with evdev tooling, uploading each supported effect type, replaying finite and infinite effects, erasing effects, changing global gain, and checking autocenter behavior.
- Negative tests should cover malformed or limited descriptors: missing delay/PBO/negative coefficient/saturation/deadband fields, device-control arrays versus bitmasks, no device-managed pool, block-load full/error statuses, and periodic-sine-only devices.

# Research: sources/linux/drivers/hid/hid-tmff.c

## Purpose
Adds force-feedback support for older ThrustMaster HID devices by locating a vendor force-feedback output field and wiring it to Linux's memless force-feedback input API.

## Important APIs/Data Structures
- `ff_rumble[]` and `ff_joystick[]`: per-device advertised force-feedback capabilities.
- `struct tmff_device`: stores the chosen HID output report and force-feedback field.
- `tmff_scale_u16()` and `tmff_scale_s8()`: convert Linux effect magnitudes into the HID field logical range.
- `tmff_play()`: memless effect callback that writes output report values and sends `HID_REQ_SET_REPORT`.
- `tmff_init()`: scans HID output reports for `THRUSTMASTER_USAGE_FF` and creates the memless FF device.

## Control Flow
`tm_probe()` parses the HID descriptor, starts hardware without generic FF, and calls `tmff_init()` with the capability list stored in `id->driver_data`. Under `CONFIG_THRUSTMASTER_FF`, initialization finds the first valid output field with at least two values and a nonzero logical range, sets the input FF bits, and registers `tmff_play()`. Effect playback handles constant and rumble effects by scaling values, applying a 2-in-1 motor swap quirk, writing field values, and requesting the HID output report.

## Dependencies
- HID report parsing and `hid_hw_request()`.
- Linux input force-feedback APIs, especially `input_ff_create_memless()`.
- `CONFIG_THRUSTMASTER_FF`; without it, `tmff_init()` is a no-op.
- ThrustMaster VID/PID constants from `hid-ids.h`.

## Integration Points
- Registered as the `"thrustmaster"` HID driver for a table of ThrustMaster gamepads and wheels.
- Coexists with HID input setup by disabling `HID_CONNECT_FF` during `hid_hw_start()` and providing its own FF implementation.
- The device table chooses rumble versus constant-force behavior through `driver_data`.

## Risks
- The FF output usage and two-field layout are assumed; devices with richer or different PID-style reports are ignored or misrepresented.
- `tmff_play()` uses `effect->u.ramp` for `FF_CONSTANT`, which is legacy behavior and should be treated carefully if effect handling is changed.
- Unknown output usages are logged but ignored, so devices with additional output fields may still initialize partially.
- If `input_ff_create_memless()` fails, the allocated `tmff_device` is freed; otherwise lifetime is owned by the input FF layer.

## Test/Build Signals
- Build with and without `CONFIG_THRUSTMASTER_FF` exercises both implementations.
- Runtime signals include warnings for bad FF fields and the info message on successful FF registration.
- Functional testing requires uploading rumble/constant effects through the input FF interface on listed hardware.

# Research: sources/linux/drivers/hid/hid-lgff.c

## Purpose

`hid-lgff.c` implements older Logitech force-feedback support for HID-compliant devices such as WingMan Cordless RumblePad and WingMan Force 3D variants. It supports rumble, constant force, and optional autocenter depending on device ID.

## Important APIs and Data Structures

- `struct dev_type` maps USB vendor/product IDs to a signed-short list of supported FF capabilities.
- Capability lists include `ff_rumble`, `ff_joystick`, and `ff_joystick_ac`.
- `hid_lgff_play()` is the memless FF callback. It handles `FF_CONSTANT` by writing centered X/Y force bytes and `FF_RUMBLE` by scaling weak/strong magnitudes into left/right motor bytes.
- `hid_lgff_set_autocenter()` sends the seven-byte autocenter command and scales 16-bit magnitude down to a 4-bit value.
- `lgff_init()` validates the output report, selects capabilities from `devices[]`, sets FF bits, creates the memless FF device, and installs autocenter when supported.

## Control Flow

The main Logitech driver calls `lgff_init()` for `LG_FF` devices. Initialization uses the first HID input device as the FF target and output report 0 as the command report. At runtime, Linux input FF calls `hid_lgff_play()` for uploaded effects; the function rewrites report values and sends `HID_REQ_SET_REPORT`. Autocenter calls use `dev->ff->set_autocenter`.

## Dependencies

This file depends on the HID core, input force-feedback memless support, and `hid-lg.h`. It expects the main driver to have parsed and started the HID device with custom FF handling.

## Integration Points

`lgff_init()` is declared in `hid-lg.h` and compiled into `hid-logitech` when `CONFIG_LOGITECH_FF` is enabled. Capabilities are exposed through the standard Linux input force-feedback API; no separate sysfs interface is created here.

## Risks

The implementation assumes a seven-value output report and that the first input device is the correct FF endpoint. Device capability selection is hardcoded by vendor/product, with `ff_joystick` as the default if no table row matches. The `CLAMP` macro is local and simple; effect values are reduced to 8-bit hardware fields. There is no explicit report locking, unlike the more complex wheel driver.

## Test and Build Signals

Build coverage is selected by `CONFIG_LOGITECH_FF`. Runtime signals include successful output report validation, correct FF bits for each known product, memless FF creation, rumble motor output on rumble devices, constant force output on joystick devices, autocenter callback availability only for `ff_joystick_ac` devices, and the informational probe log from `lgff_init()`.

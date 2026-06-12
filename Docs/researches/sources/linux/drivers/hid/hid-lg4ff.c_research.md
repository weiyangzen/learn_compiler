# Research: sources/linux/drivers/hid/hid-lg4ff.c

## Purpose

`hid-lg4ff.c` provides advanced force-feedback and configuration support for Logitech gaming wheels, including Driving Force, Formula Force/Formula GP variants, MOMO wheels, DFP, G25, DFGT, G27, G29, and Wii Speed Force Wireless. It adds constant force/autocenter support, wheel rotation range control, pedal combining, multimode wheel identification/switching, optional RPM LEDs, and raw input adjustments.

## Important APIs and Data Structures

- `struct lg4ff_wheel_data` stores product ID, real product ID, combine-pedals state, current/min/max range, alternate-mode metadata, LED state, and a wheel-specific range setter.
- `struct lg4ff_device_entry` owns the shared output report, a spinlock protecting it, and `lg4ff_wheel_data`.
- `lg4ff_devices[]` describes supported wheels, FF capabilities, allowed range, and range command function.
- `lg4ff_multimode_wheels[]`, `lg4ff_alternate_modes[]`, and wheel identification tables map reported PID plus USB `bcdDevice` to real wheel models and supported compatibility modes.
- `lg4ff_play()` sends constant force commands through the shared output report.
- `lg4ff_set_autocenter_default()` and `lg4ff_set_autocenter_ffex()` implement two autocenter command formats.
- Sysfs attributes `combine_pedals`, `range`, `real_id`, and `alternate_modes` expose runtime configuration.
- `lg4ff_adjust_input_event()` and `lg4ff_raw_event()` modify input behavior for DFP range scaling and combined pedal emulation.

## Control Flow

`hid-lg.c` calls `lg4ff_init()` for `LG_FF4` devices. Initialization validates the output report, attaches a `lg4ff_device_entry` to `lg_drv_data->device_props`, identifies multimode wheels from reported product ID and `bcdDevice`, and may switch a wheel from Driving Force compatibility mode to native mode. If a switch command succeeds, the wheel will USB reset and initialization stops early.

For devices continuing initialization, the driver finds the wheel descriptor, sets FF bits, creates a memless FF device, initializes wheel data, installs the correct autocenter callback, creates sysfs files, sets max rotation range, and optionally registers five RPM LEDs for G27/G29. Runtime force feedback, autocenter, range changes, LED changes, and compatibility mode switches all serialize writes to the shared output report with `report_lock`.

The main Logitech driver's `event` callback delegates to `lg4ff_adjust_input_event()` for DFP X-axis scaling when a range below full scale is active. Its `raw_event` callback delegates to `lg4ff_raw_event()` to rewrite pedal bytes when `combine_pedals` is enabled. `lg4ff_deinit()` removes sysfs files, unregisters LEDs, clears `device_props`, and frees the entry.

## Dependencies

This file depends on HID, USB descriptors, input FF memless support, optional LED class support, `usbhid`, `hid-ids.h`, `hid-lg.h`, and `hid-lg4ff.h`. It also depends on the `lg4ff_no_autoswitch` module parameter exported by `hid-lg.c` when `CONFIG_LOGIWHEELS_FF` is enabled.

## Integration Points

The external entry points are `lg4ff_init()`, `lg4ff_deinit()`, `lg4ff_adjust_input_event()`, and `lg4ff_raw_event()`, declared in `hid-lg4ff.h` and called from `hid-lg.c`. Userspace integration is through standard input FF, sysfs device attributes for wheel behavior, and LED class RPM indicators on supported wheels. Multimode switching intentionally causes device detach/reset for some target modes.

## Risks

The driver uses many hardcoded command byte sequences and raw report offsets by wheel model. Wrong product identification can send unsupported compatibility commands or expose incorrect ranges. The early-return path after successful native-mode switch leaves allocated `device_props` for the current disappearing device until teardown, so remove must still be robust. Sysfs stores use `simple_strtoul()` and clamp or ignore out-of-range values rather than returning detailed validation errors. Raw pedal combining rewrites report bytes in place and must match each product's report layout. Shared output report access is protected, but all command paths depend on `device_props` lifetime owned by the main driver.

## Test and Build Signals

Build coverage is selected by `CONFIG_LOGIWHEELS_FF`. Runtime signals include successful output report validation, `FF_CONSTANT` and `FF_AUTOCENTER` capability exposure where expected, sysfs files appearing for combine/range and multimode files only on multimode wheels, native autoswitch behavior controlled by `lg4ff_no_autoswitch`, range changes affecting physical stop/input scaling, combined pedals producing expected axis values, RPM LEDs registering on G27/G29 when LED class is enabled, and clean `lg4ff_deinit()` cleanup on unplug.

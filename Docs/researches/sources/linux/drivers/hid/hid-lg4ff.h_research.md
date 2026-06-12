# Research: sources/linux/drivers/hid/hid-lg4ff.h

## Purpose

`hid-lg4ff.h` is the private interface between the main Logitech HID driver and the Logitech gaming wheel force-feedback implementation. It declares wheel-specific initialization, teardown, event adjustment, and raw-event hooks when wheel FF support is enabled.

## Important APIs and Data Structures

- `lg4ff_no_autoswitch` is declared as an external module parameter owned by `hid-lg.c`; `hid-lg4ff.c` reads it to decide whether multimode wheels should switch to native mode automatically.
- `lg4ff_adjust_input_event()` lets the wheel driver replace selected input events, especially DFP X-axis values adjusted for configured rotation range.
- `lg4ff_raw_event()` lets the wheel driver rewrite raw input reports, primarily for combined-pedal emulation.
- `lg4ff_init()` and `lg4ff_deinit()` attach and detach wheel force-feedback state.
- Disabled `CONFIG_LOGIWHEELS_FF` builds provide no-op or failing stubs so `hid-lg.c` still compiles.

## Control Flow

The header itself has no runtime flow. `hid-lg.c` includes it, calls `lg4ff_init()` during probe for `LG_FF4` devices, delegates `event` and `raw_event` callbacks while the quirk is active, and calls `lg4ff_deinit()` during remove. If wheel FF is disabled, the stubs make initialization fail and event/raw hooks do nothing.

## Dependencies

The declarations use `struct hid_device`, `struct hid_field`, `struct hid_usage`, and `struct lg_drv_data` types supplied by the includer through HID headers and `hid-lg.h`. The header depends on `CONFIG_LOGIWHEELS_FF`.

## Integration Points

This file is the narrow contract connecting `hid-lg.c` to `hid-lg4ff.c`. It keeps wheel-specific code out of the main driver while still allowing the main callback path to hand off events and raw reports after HID input parsing.

## Risks

The enabled and disabled paths intentionally differ: disabled builds silently ignore event/raw adjustment but return `-1` from init/deinit stubs. If a device table entry still marks a device as `LG_FF4` without the corresponding object available, probe can fail. The interface passes opaque `struct lg_drv_data *`, so `hid-lg4ff.c` and `hid-lg.c` must maintain compatible expectations for `device_props`.

## Test and Build Signals

Build signals are successful compilation with `CONFIG_LOGIWHEELS_FF=y/m` and with it disabled. Runtime validation is indirect: FF4 devices should initialize wheel sysfs/FF behavior when enabled, while non-FF4 devices should not call these hooks in a meaningful way.

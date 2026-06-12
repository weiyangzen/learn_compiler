# Research: sources/linux/drivers/hid/hid-haptic.h

## Purpose
`hid-haptic.h` declares the shared data structures and APIs for HID haptic support. It allows HID drivers to compile against real haptic support when `CONFIG_HID_HAPTIC` is enabled and against no-op stubs when it is disabled.

## Important APIs/data structures
The header defines ordinal constants for `WAVEFORMNONE` and `WAVEFORMSTOP`, host/device mode constants, `struct hid_haptic_effect`, `struct hid_haptic_effect_node`, and `struct hid_haptic_device`. `struct hid_haptic_device` carries HID/input device pointers, auto/manual trigger reports and locks, force/pressure calibration state, mode/defaults, vendor waveform data, waveform/duration maps, press/release ordinals, per-effect state, and a stop effect. Public APIs cover feature mapping, pressure-unit checks, input mapping/configuration, initialization, press/release handling, and pressure sum reset/increment.

## Control flow
With `CONFIG_HID_HAPTIC`, the header exposes external functions implemented by `hid-haptic.c`. Without it, inline stubs return neutral values: mapping does nothing, pressure check returns false, input mapping/configured return 0, initialization returns 0, and pressure helpers do nothing.

## Dependencies
The header depends on `<linux/hid.h>` and types from the HID/input/workqueue/list/mutex ecosystem included through kernel headers. Its declarations are tightly coupled to `hid-haptic.c`.

## Integration points
Other HID drivers include this header to gather haptic report metadata during HID parse and to create FF_HAPTIC support during input setup. The stubs let those drivers avoid `#ifdef` blocks around most haptic calls.

## Risks
The disabled stubs can make callers believe initialization succeeded while no haptic support was installed, so callers must treat haptics as optional. The header declares `hid_haptic_handle_press_release()` but the listed implementation file does not define a real exported implementation in the visible source, which is a build/link risk if any enabled caller references it. The structure layout is shared API for in-tree users and should change carefully.

## Test/build signals
Build validation should cover both `CONFIG_HID_HAPTIC=y/m` and disabled configurations. Enabled builds should link every declared non-inline API used by callers. Disabled builds should verify callers compile and degrade without advertising haptic effects.

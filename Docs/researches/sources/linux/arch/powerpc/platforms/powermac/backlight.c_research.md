# Research: sources/linux/arch/powerpc/platforms/powermac/backlight.c

## Purpose
Implements shared PowerMac backlight control helpers, including brightness stepping from key events and compatibility shims for legacy PMU-style brightness values. It is a coordination layer over the active `backlight_device`.

## Important APIs/Data Structures
Exports the global `pmac_backlight`, `pmac_backlight_mutex`, and helper symbol `pmac_has_backlight_type()`. Key routines include `pmac_backlight_key()`, `pmac_backlight_set_legacy_brightness_pmu()`, `pmac_backlight_set_legacy_brightness()`, `pmac_backlight_get_legacy_brightness()`, `pmac_backlight_disable()`, and `pmac_backlight_enable()`, with workqueue handlers used to defer interrupt-context requests.

## Control Flow
Interrupt-context key or PMU brightness events only queue work and record the latest requested direction/level. Worker functions then lock the shared backlight pointer, clamp brightness to valid ranges, convert between legacy 0-15 levels and the driver’s native `max_brightness`, and call `backlight_update_status()` unless kernel backlight control has been disabled.

## Dependencies
Depends on the generic backlight subsystem, OF property matching for backlight type checks, PMU/ADB-era platform conventions, workqueues, atomics, and the shared global `backlight_device` pointer registered by another driver. It is a helper library, not the actual hardware driver.

## Integration Points
Used by PowerMac input and PMU paths to adjust brightness in a uniform way. Exported symbols allow the concrete backlight driver and other PowerMac support code to coordinate ownership and temporary disablement.

## Risks
The design intentionally tolerates races in queued key state because human input rates are low, so exact per-event ordering is not guaranteed. The global single-device assumption also means the helper is only correct for the PowerMac model where one internal display backlight matters.

## Test/Build Signals
Build signal is successful export of the shared helpers when `CONFIG_PMAC_BACKLIGHT` is enabled. Runtime signal is correct response to brightness keys and PMU requests, proper clamping and legacy scaling, and safe disable/enable interaction with old userspace or firmware-assisted control flows.

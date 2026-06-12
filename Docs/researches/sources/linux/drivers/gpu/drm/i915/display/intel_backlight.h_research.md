# Research: sources/linux/drivers/gpu/drm/i915/display/intel_backlight.h

## Purpose

`intel_backlight.h` declares the internal i915 display backlight API. It allows connector, panel, modeset, ACPI, and optional Linux backlight-class code to initialize, operate, and tear down backlight support without exposing hardware-specific implementation details.

## Important APIs and Data Structures

- Initialization and cleanup: `intel_backlight_init_funcs()`, `intel_backlight_setup()`, and `intel_backlight_destroy()`.
- Modeset operations: `intel_backlight_enable()`, `intel_backlight_update()`, and `intel_backlight_disable()`.
- Brightness setting and conversion: `intel_backlight_set_acpi()`, `intel_backlight_set_pwm_level()`, `intel_backlight_invert_pwm_level()`, `intel_backlight_level_to_pwm()`, and `intel_backlight_level_from_pwm()`.
- Optional backlight class registration: `intel_backlight_device_register()` and `intel_backlight_device_unregister()`, with static no-op stubs when `CONFIG_BACKLIGHT_CLASS_DEVICE` is disabled.
- Forward-declared types include connector, panel, encoder, atomic state, CRTC state, connector state, and pipe identifiers.

## Control Flow

The header supports a lifecycle where panel code first chooses functions, setup records hardware capabilities and initial level, modeset paths enable/update/disable the backlight, user/ACPI callbacks adjust levels, and destroy releases any PWM resource. Conditional compilation keeps call sites simple regardless of backlight class support.

## Dependencies

The header includes only `<linux/types.h>` and relies on forward declarations for i915/DRM structures. Consumers need full type definitions when accessing fields. The implementation depends on Linux backlight/PWM, display registers, VBT-derived panel data, and generation-specific display helpers.

## Integration Points

This header is consumed by display connector, panel, modeset, and possibly ACPI/backlight integration code. It is the contract between generic panel lifecycle code and the hardware-specific implementation in `intel_backlight.c`.

## Risks

The public conversion helpers assume that `panel->backlight` min/max and PWM fields are initialized. Calling enable/update before setup or after destroy can produce invalid register writes in the implementation. The optional class-device stubs intentionally hide configuration differences, so tests must cover both build modes.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_BACKLIGHT_CLASS_DEVICE=y` and with it disabled. Runtime validation is tied to `intel_backlight.c`: successful setup logs, brightness adjustment through sysfs/ACPI, correct enable/disable during modesets, and clean destroy without leaked PWM devices.

# Research: sources/linux/include/linux/backlight.h

## Purpose
This header defines the Linux backlight class interface used by panel, GPU, platform, and firmware drivers to expose brightness and power control through a common device model and sysfs interface.

## Important APIs/Data Structures
Important enums include `backlight_update_reason`, `backlight_type`, and `backlight_scale`. `struct backlight_ops` defines driver callbacks such as `update_status`, `get_brightness`, and `controls_device`. `struct backlight_properties` holds brightness, max brightness, power, type, FB blanking state, and scale. `struct backlight_device` contains properties, locking, ops, class device state, and use count. Registration APIs include `backlight_device_register()`, `devm_backlight_device_register()`, unregister helpers, lookup helpers, and brightness setters.

## Control Flow
Drivers register a backlight with ops and initial properties. Core code changes properties, takes `update_lock`, calls `update_status`, and expects drivers to use `backlight_is_blank()` and `backlight_get_brightness()`.

## Dependencies
It depends on device core, mutexes, types, optional OF support, and `CONFIG_BACKLIGHT_CLASS_DEVICE`.

## Integration Points
Display drivers, framebuffer blank notifications, device tree lookup, sysfs brightness control, suspend/resume, and hotkey handlers connect through this interface.

## Risks
Risks include drivers modifying core-maintained state, lock misuse around `ops`, missing blank-state handling, and ambiguity when multiple backlights can control one display.

## Test/Build Signals
Build both reachable and stubbed class-device configurations. Runtime signals include sysfs brightness changes, suspend/resume update callbacks, OF lookup results, and correct blank notification behavior.

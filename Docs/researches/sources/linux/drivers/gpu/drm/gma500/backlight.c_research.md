# Research: sources/linux/drivers/gpu/drm/gma500/backlight.c

## Purpose
This file provides common GMA500 backlight state management and optional Linux backlight class-device registration, delegating hardware-specific PWM operations to chipset ops.

## Important APIs/Data Structures
Public APIs are `gma_backlight_enable()`, `gma_backlight_disable()`, `gma_backlight_set()`, `gma_backlight_init()`, and `gma_backlight_exit()`. `gma_backlight_ops` implements `get_brightness` and `update_status` for the backlight class. Driver-private fields used include `backlight_enabled`, `backlight_level`, `backlight_device`, and `dev_priv->ops->backlight_*`.

## Control Flow
Initialization sets the logical backlight enabled flag and default level, runs the chipset `backlight_init`, then consults `acpi_video_backlight_use_native()`. If native backlight should be used and backlight class support is built, it registers a raw backlight device. Updates clamp brightness to at least 1 percent and call `gma_backlight_set()`, which stores the level and forwards to hardware only when enabled. Exit unregisters the class device.

## Dependencies
Depends on Linux backlight class APIs, ACPI video backlight policy, DRM logging, `psb_drv` private state, chipset ops, and register definitions indirectly through chipset callbacks.

## Integration Points
Cedarview supplies `cdv_backlight_init`, `cdv_get_brightness`, and `cdv_set_brightness` through `cdv_chip_ops`. LVDS/eDP power paths call `gma_backlight_enable()` and `gma_backlight_disable()` when sequencing panels.

## Risks
Brightness 0 is coerced to 1 in the class update path, so full off is represented by disable rather than brightness level. If ACPI selects firmware/video backlight, native registration is skipped but internal driver calls still manipulate hardware. Missing chipset ops would be fatal because the common code calls through them without local fallback for init/set.

## Test/Build Signals
Test with ACPI native and non-native backlight policy, `CONFIG_BACKLIGHT_CLASS_DEVICE` on/off, LVDS/eDP DPMS cycles, and reads through `/sys/class/backlight`. Build signal is conditional compilation of `gma_backlight_ops` references.

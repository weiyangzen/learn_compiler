# Research: sources/linux/drivers/video/fbdev/core/fb_backlight.c

## Purpose
This file provides optional fbdev-to-backlight glue. It builds a default brightness curve, exposes the backlight device attached to an `fb_info`, and notifies backlight consumers when framebuffer blanking changes.

## Important APIs and Data Structures
The exported functions are `fb_bl_default_curve()`, `fb_bl_device()`, and `fb_bl_notify_blank()`. They operate on `struct fb_info` fields `bl_curve`, `bl_curve_mutex`, `bl_dev`, `blank`, and `device`, and use `FB_BACKLIGHT_LEVELS` plus backlight core notifications.

## Control Flow
When `CONFIG_FB_BACKLIGHT` is enabled, `fb_bl_default_curve()` locks the curve mutex, sets index 0 to the off value, reserves the first sixteenth of levels for the minimum brightness, and linearly interpolates the rest to max. `fb_bl_notify_blank()` compares old and new blank states and notifies either the bound backlight device or all backlights for the framebuffer device.

## Dependencies
The code depends on the Linux backlight subsystem, fbdev's `struct fb_info`, mutex protection for the brightness curve, and blanking constants such as `FB_BLANK_UNBLANK`.

## Integration Points
`framebuffer_alloc()` initializes the curve mutex when backlight support is enabled, and fbdev blanking paths can call `fb_bl_notify_blank()` after `info->blank` changes. Drivers can call `fb_bl_default_curve()` to seed a predictable brightness mapping.

## Risks
If no `bl_dev` is attached, the notification fans out through `backlight_notify_blank_all()`, which may affect multiple backlights associated with the device. Callers must hold or sequence blank state updates so `old_blank` and `info->blank` represent a real transition. The default curve assumes `max >= min`.

## Test and Build Signals
Build coverage requires `CONFIG_FB_BACKLIGHT`. Runtime signals include a populated nonzero brightness curve, `fb_bl_device()` returning the attached backlight, and backlight blank notifications matching fbdev blank/unblank transitions.

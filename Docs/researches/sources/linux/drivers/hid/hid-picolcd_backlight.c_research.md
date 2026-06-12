# Research: sources/linux/drivers/hid/hid-picolcd_backlight.c

## Purpose

This file adds Linux backlight class support for PicoLCD brightness control. It maps backlight brightness and power state to the device's `REPORT_BRIGHTNESS` HID output report.

## Important APIs and Data Structures

The main callbacks are `picolcd_get_brightness()` and `picolcd_set_brightness()` in `struct backlight_ops`. Public entry points are `picolcd_init_backlight()`, `picolcd_exit_backlight()`, `picolcd_resume_backlight()`, and, under power management, `picolcd_suspend_backlight()`. State is stored in `struct picolcd_data` fields `backlight`, `lcd_brightness`, and `lcd_power`.

## Control Flow

Initialization validates that the brightness report has one 8-bit field, registers a raw backlight device named after the HID device, sets maximum and default brightness to `0xff`, stores the backlight pointer, and immediately sends the initial brightness. Updates cache brightness and power, take `data->lock`, write either the brightness or zero into the HID field depending on `BACKLIGHT_POWER_ON`, and submit `HID_REQ_SET_REPORT` unless the device has failed.

Suspend temporarily sends brightness zero while preserving the cached power state. Resume sends the cached brightness again.

## Dependencies

The file depends on HID core, the backlight subsystem, and shared PicoLCD definitions. It uses `picolcd_out_report()` from the core/header and the common `picolcd_data` lock and status flags.

## Integration Points

`picolcd_probe_lcd()` in the core initializes this module with `REPORT_BRIGHTNESS`. Framebuffer registration can associate the fbdev backlight pointer when both fb and backlight support are enabled. Core suspend, resume, and reset-resume call the exported backlight helpers.

## Risks

The code assumes `picolcd_exit_backlight()` is only called after successful initialization; unregistering a NULL backlight would be unsafe if call ordering changed. HID report shape validation protects normal probe. Brightness is masked to 8 bits, matching the protocol but silently truncating wider values.

## Test and Build Signals

Build requires `CONFIG_HID_PICOLCD_BACKLIGHT` and backlight support. Runtime validation includes a registered backlight device, brightness writes causing HID brightness reports, suspend turning the light off, and resume/reset restoring the cached brightness.

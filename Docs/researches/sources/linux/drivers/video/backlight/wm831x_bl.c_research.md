# Research: sources/linux/drivers/video/backlight/wm831x_bl.c

## Purpose
This file implements a backlight driver for WM831x PMIC current sinks. It programs one current sink and the DC4 boost converter, exposing brightness as a raw backlight level selected from supported ISINK current values.

## Important APIs and Data Structures
`struct wm831x_backlight_data` stores the parent `struct wm831x`, selected current-sink register, and cached brightness. Platform configuration comes from `struct wm831x_backlight_pdata`, including selected ISINK and maximum current.

The backlight operations are `wm831x_backlight_update_status()` and `wm831x_backlight_get_brightness()`, backed by `wm831x_backlight_set()`.

## Control Flow
Probe reads parent platform data, validates max current against `wm831x_isinkv_values`, chooses current sink 1 or 2, unlocks protected registers to configure DC4 feedback source, allocates state, registers a raw backlight, initializes brightness to maximum supported current step, disables DC4 if already enabled, and applies the initial brightness.

`wm831x_backlight_set()` detects power-up and power-down transitions based on cached brightness. Power-up enables ISINK, then DC4, writes current selection, and enables drive. Power-down disables DC4 first, then clears ISINK drive/enable. On transition errors it shuts down both DC4 and ISINK for safety.

## Dependencies
The driver depends on WM831x MFD core, WM831x platform data, WM831x regulator/current-sink constants, platform device probing, and the backlight core.

## Integration Points
It binds as platform driver `wm831x-backlight` and requires parent WM831x platform data to describe backlight settings. It integrates with display users through `/sys/class/backlight/wm831x`.

## Risks
No device-tree parser is present, so DT-only systems need platform-data bridging. Current limits are rounded down to supported values, which may reduce maximum brightness. Power sequencing is critical: ISINK and DC4 order is deliberately different for up/down transitions. The module author string in the source appears to have an unmatched angle-bracket quote, a cosmetic metadata issue.

## Test and Build Signals
Build with WM831x MFD and backlight support. Runtime tests should validate invalid missing platform data, invalid ISINK selection, max-current rounding warnings, brightness zero/nonzero transitions, cached `get_brightness()`, and safety shutdown behavior on injected register-write failures.

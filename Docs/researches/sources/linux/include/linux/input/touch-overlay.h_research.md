# Research: sources/linux/include/linux/input/touch-overlay.h

## Purpose
Declares helpers for applying touchscreen overlay geometry to input devices.

## Important APIs/Data Structures
Defines overlay-related parsing/reporting interfaces for touch coordinates and input device adjustment.

Structures: `struct input_dev`.
Representative macros/constants: `_TOUCH_OVERLAY`.
Representative prototypes/inlines: `int touch_overlay_map(struct list_head *list, struct input_dev *input);`; `void touch_overlay_get_touchscreen_abs(struct list_head *list, u16 *x, u16 *y);`; `bool touch_overlay_mapped_touchscreen(struct list_head *list);`; `void touch_overlay_sync_frame(struct list_head *list, struct input_dev *input);`.

## Control Flow
A touchscreen driver can parse overlay properties and adjust reported coordinates to account for masked or transformed touch areas.

## Dependencies
- Direct includes: `linux/types.h`.

## Integration Points
Works with touchscreen property parsing and input absolute axis reporting.

## Risks
Overlay configuration is geometry-sensitive. Incorrect dimensions or offsets cause systematic coordinate errors.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.

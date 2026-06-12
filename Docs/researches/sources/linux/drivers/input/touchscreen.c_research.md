# Research: sources/linux/drivers/input/touchscreen.c

## Purpose

This file provides shared helper functions for touchscreen and two-dimensional pointing-device drivers. It parses common firmware properties into input ABS parameters and applies axis inversion and swapping when reporting coordinates.

## Important APIs/Data Structures

Exported APIs are `touchscreen_parse_properties()`, `touchscreen_set_mt_pos()`, and `touchscreen_report_pos()`. The important caller-visible data structure is `struct touchscreen_properties`, which records max X/Y and booleans for invert X, invert Y, and swap X/Y.

Internal helpers are `touchscreen_get_prop_u32()`, `touchscreen_set_params()`, and `touchscreen_apply_prop_to_x_y()`.

## Control Flow

`touchscreen_parse_properties()` allocates ABS info, chooses single-touch or multitouch axes, reads properties such as `touchscreen-min-x`, `touchscreen-size-x`, `touchscreen-fuzz-x`, the matching Y properties, pressure max/fuzz, and boolean inversion/swap properties. When properties are present, it updates ABS min/max/fuzz values. If a `touchscreen_properties` output pointer is supplied, it stores axis transform flags and normalizes ABS ranges for inverted axes, then swaps ABS info if requested.

`touchscreen_set_mt_pos()` applies the stored transform and writes an `input_mt_pos`. `touchscreen_report_pos()` applies the same transform and reports either `ABS_X/ABS_Y` or `ABS_MT_POSITION_X/ABS_MT_POSITION_Y`.

## Dependencies

The file depends on device property APIs, the input core, multitouch structures, module exports, and the public `linux/input/touchscreen.h` helper interface.

## Integration Points

Touchscreen drivers call the parse helper after setting initial ABS ranges and before registering the input device. Runtime reporting paths call `touchscreen_report_pos()` or `touchscreen_set_mt_pos()` to keep coordinate transforms consistent with firmware.

## Risks

Drivers must set up the relevant ABS axes before parsing; otherwise `touchscreen_set_params()` warns and ignores property values. `touchscreen-size-*` is interpreted as maximum plus one, so zero or invalid firmware sizes can produce bad ranges. Inversion stores original max values before normalizing ABS minimum to zero, so caller code should use the helper consistently after parsing.

## Test/Build Signals

Build coverage comes from the input core helper object and users of `touchscreen_parse_properties()`. Runtime tests should check default retention when properties are absent, single-touch and multitouch axis selection, min/size/fuzz parsing, pressure parsing, inverted axes, swapped axes, and final reported coordinates.

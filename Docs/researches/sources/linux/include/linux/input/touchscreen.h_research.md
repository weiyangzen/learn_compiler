# Research: sources/linux/include/linux/input/touchscreen.h

## Purpose
Provides common touchscreen property parsing and coordinate reporting helpers.

## Important APIs/Data Structures
`struct touchscreen_properties` stores max x/y, fuzz, inversion, and swap flags. `touchscreen_parse_properties()`, `touchscreen_set_mt_pos()`, and `touchscreen_report_pos()` apply firmware-described transforms to single-touch or multitouch coordinates.

Structures: `struct input_dev`, `struct input_mt_pos`, `struct touchscreen_properties`.

## Control Flow
Probe parses properties into a cached structure; event paths transform raw controller coordinates and report them through input ABS or ABS_MT axes.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Used by many touchscreen drivers and the multitouch helper API.

## Risks
Coordinate transforms must match panel orientation. Applying parsing twice or mixing raw/transformed coordinates produces inverted or swapped input.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.

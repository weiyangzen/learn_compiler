# Research: sources/linux/include/linux/input/vivaldi-fmap.h

## Purpose
Defines function-row metadata for Vivaldi keyboard layouts.

## Important APIs/Data Structures
`VIVALDI_MAX_FUNCTION_ROW_KEYS` limits the function row, and `struct vivaldi_data` stores the number of function-row keys plus their keycode mapping.

Structures: `struct vivaldi_data`.
Representative macros/constants: `VIVALDI_MAX_FUNCTION_ROW_KEYS`.

## Control Flow
Keyboard drivers fill or parse Vivaldi function-row data and expose consistent top-row key behavior.

## Dependencies
- Direct includes: `linux/types.h`.

## Integration Points
Used by ChromeOS/Vivaldi-aware keyboard input drivers and firmware parsing code.

## Risks
The fixed maximum bounds array usage. Incorrect key counts or keycode order changes user-visible keyboard layout.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.

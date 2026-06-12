# Research: sources/linux/include/linux/input/sh_keysc.h

## Purpose
Defines platform data for SuperH key scan controller input support.

## Important APIs/Data Structures
`struct sh_keysc_info` describes mode, scan timing, delay, keycodes, and keycode count.

Structures: `struct sh_keysc_info`.
Representative macros/constants: `__SH_KEYSC_H__`, `SH_KEYSC_MAXKEYS`.

## Control Flow
The platform driver uses this data to configure scan controller mode and translate scan results into input keycodes.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Used by SH architecture/platform keypad code and the input subsystem.

## Risks
Mode and timing are hardware-specific. Bad keycode count or table pointer corrupts key mapping.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.

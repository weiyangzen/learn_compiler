# Research: sources/linux/include/linux/input/samsung-keypad.h

## Purpose
Defines platform data for Samsung matrix keypad controllers.

## Important APIs/Data Structures
`struct samsung_keypad_platdata` carries keymap data, row/column counts, debounce delay, wakeup behavior, and GPIO configuration flag.

Structures: `struct samsung_keypad_platdata`.
Representative macros/constants: `SAMSUNG_MAX_ROWS`, `SAMSUNG_MAX_COLS`.
Representative prototypes/inlines: `void (*cfg_gpio)(unsigned int rows, unsigned int cols);`.

## Control Flow
The Samsung keypad driver consumes the platform data to configure the matrix, debounce scanning, wakeup, and input keymap.

## Dependencies
- Direct includes: `linux/input/matrix_keypad.h`.

## Integration Points
Builds on matrix keypad data and input core registration.

## Risks
Incorrect row/column counts or keymap pointers produce wrong key events; wakeup flags affect suspend/resume behavior.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.

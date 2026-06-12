# Research: sources/linux/include/linux/input/matrix_keypad.h

## Purpose
Provides matrix keypad keymap encoding helpers and parser/build APIs.

## Important APIs/Data Structures
Macros encode/decode row, column, and key value (`KEY`, `KEY_ROW`, `KEY_COL`, `KEY_VAL`) and compute scan codes. `struct matrix_keymap_data`, `matrix_keypad_build_keymap()`, and `matrix_keypad_parse_properties()` support static and firmware-described keymaps.

Structures: `struct device`, `struct input_dev`, `struct matrix_keymap_data`.
Representative macros/constants: `MATRIX_MAX_ROWS`, `MATRIX_MAX_COLS`, `KEY`, `KEY_ROW`, `KEY_COL`, `KEY_VAL`, `MATRIX_SCAN_CODE`.

## Control Flow
Driver obtains keymap data, builds an input keycode table for row/column scan codes, then reports pressed keys from scan results.

## Dependencies
- Direct includes: `linux/types.h`.

## Integration Points
Used by matrix keypad drivers, firmware property parsing, and input keycode setup.

## Risks
Rows/columns are capped at 32. Inconsistent row_shift or malformed keymap entries produce wrong scan-code mapping.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.

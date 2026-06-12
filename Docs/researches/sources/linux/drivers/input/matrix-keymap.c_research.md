# Research: sources/linux/drivers/input/matrix-keymap.c

## Purpose

This file provides shared helpers for matrix-keyboard bindings. It parses matrix dimensions and keymap properties, expands encoded row/column/key values into input keycode arrays, and exports these helpers to keypad drivers.

## Important APIs/Data Structures

- `matrix_keypad_parse_properties()` reads `keypad,num-rows` and `keypad,num-columns` from firmware properties.
- `matrix_keypad_build_keymap()` is the exported keymap builder used by many matrix keypad drivers.
- `matrix_keypad_parse_keymap()` reads a firmware keymap property, defaulting to `linux,keymap`.
- `matrix_keypad_map_key()` validates each encoded key and populates `input_dev->keycode` and `input_dev->keybit`.
- Encoded key helpers such as `KEY_ROW`, `KEY_COL`, `KEY_VAL`, and `MATRIX_SCAN_CODE` come from `<linux/input/matrix_keypad.h>`.

## Control Flow

Drivers call `matrix_keypad_parse_properties()` to get matrix dimensions. They then call `matrix_keypad_build_keymap()` with platform `matrix_keymap_data` or a firmware property. The builder ensures `input_dev->dev.parent` exists, allocates a managed keymap if none is supplied, initializes input keycode metadata and EV_KEY capability, then either maps platform entries or parses the firmware property. Each entry is range-checked against supplied rows/columns before being stored at the calculated scan code index. `KEY_RESERVED` is cleared from capabilities at the end.

## Dependencies

The file depends on generic device properties, input core, matrix-keypad header macros, devm allocation, and module/export infrastructure.

## Integration Points

It is a cross-driver library used by platform, I2C, MFD, and MMIO keypad drivers. The exported symbols are GPL-visible and form the shared contract for `linux,keymap` style bindings.

## Risks

Callers must supply the correct row/column dimensions and set `input_dev->dev.parent` before building. A wrong `cols` value changes `row_shift`, which changes every scan-code index. Oversized or malformed firmware keymaps reject the caller's probe.

## Test/Build Signals

Signals include successful symbol export, keymap allocation when `keymap` is NULL, expected `keycodemax`, EV_KEY bit set, invalid row/column entries producing errors, and downstream drivers reporting scan codes matching the encoded keymap.

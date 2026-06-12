# Research: sources/linux/drivers/input/keyboard/adp5585-keys.c

## Purpose
This file implements keypad support for ADP5585 and ADP5589 MFD devices. It parses firmware-defined keypad pins, builds a matrix keymap, configures keypad pin function registers, and reports key events delivered through the parent device notifier chain.

## Important APIs and Data Structures
- `struct adp5585_kpad_chip` describes per-chip key event range and matrix size limits.
- `struct adp5585_kpad` stores chip info, notifier, input device, keycode table, device pointer, keypad pin bitmap, and row shift.
- `adp5585_keys_parse_fw()` reads `adi,keypad-pins`, reserves parent pins, derives matrix dimensions, builds the matrix keymap, and enables repeat if requested.
- `adp5585_keys_setup()` writes pin configuration registers based on the keypad bitmap.
- `adp5585_keys_ev_handle()` converts parent key events into matrix scan codes and input key reports.

## Control Flow
Probe gets the parent `struct adp5585_dev`, requires an IRQ, allocates state and input, reads revision, sets input identity, shares the parent firmware node, parses keypad firmware properties, configures hardware pins, registers a blocking notifier callback, installs managed cleanup actions, and registers the input device. Parent event notifications arrive as key event numbers plus press state; matching keypad events are converted to row/column scan codes and reported.

## Dependencies
The driver depends on the ADP5585 MFD core, regmap, platform devices, firmware properties, notifier chains, input matrix keymap helpers, and bitmap/find helpers. Kconfig selects `INPUT_MATRIXKMAP` and depends on `MFD_ADP5585`.

## Integration Points
It registers platform IDs `adp5585-keys` and `adp5589-keys`. It shares pin-usage state with the parent ADP5585 device, so keypad pins cannot conflict with other child functions. Special unlock/reset events from the parent are validated against keypad pins.

## Risks
Firmware keypad pins must include at least one row and one column and must not conflict with other pin users. Matrix dimensions are inferred from highest row/column, so sparse keypads create holes in software scan codes. Event validation rejects unlock/reset keys not present in the keypad. Register setup assumes supported devices have at most eight rows as noted in the source comment.

## Test and Build Signals
Build requires `CONFIG_KEYBOARD_ADP5585`, MFD ADP5585, and matrix keymap support. Runtime tests should cover valid/invalid `adi,keypad-pins`, pin conflicts, sparse matrices, notifier press/release delivery, special event validation, and ADP5585 versus ADP5589 size limits.

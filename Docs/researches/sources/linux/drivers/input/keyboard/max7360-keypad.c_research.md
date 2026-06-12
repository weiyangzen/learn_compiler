# Research: sources/linux/drivers/input/keyboard/max7360-keypad.c

## Purpose
Platform child driver for the MAX7360 keypad block. It uses the parent MFD regmap to report matrix key FIFO events and configure debounce/wakeup.

## Important APIs and Data Structures
`struct max7360_keypad` stores input, row/column counts, debounce, IRQ, parent regmap, and keycodes. It uses MAX7360 register/field definitions from `<linux/mfd/max7360.h>` plus matrix keypad helpers.

## Control Flow
Probe gets parent regmap and named IRQ `intk`, parses matrix properties and debounce from the parent firmware node, allocates input, builds a keymap from parent `linux,keymap`, requests threaded IRQ, registers input, initializes debounce/interrupt timing, and sets wake IRQ. Open clears sleep; close sets sleep. The IRQ reads FIFO, handles overflow by polling until a non-overflow value, ignores empty FIFO, decodes row/col/release, and reports scan/key events.

## Dependencies
Depends on MAX7360 MFD parent, regmap, firmware node IRQ lookup, matrix keypad properties, `dev_pm_set_wake_irq()`, and input core.

## Integration Points
Platform driver `max7360-keypad` under the MAX7360 parent. It reads parent-node keymap and matrix sizing, not only child-node properties.

## Risks
The keymap builder allocates temporary keymap data and relies on `matrix_keypad_build_keymap()` copying into driver storage. FIFO overflow recovery polls for only up to 1 ms. Row shift is derived from configured columns and must match keymap encoding.

## Test and Build Signals
Test with parent regmap/IRQ availability, property validation, debounce bounds, sleep bit changes on open/close, FIFO overflow/empty paths, and wake IRQ cleanup on remove.

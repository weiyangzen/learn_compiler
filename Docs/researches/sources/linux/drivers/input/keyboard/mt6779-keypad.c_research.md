# Research: sources/linux/drivers/input/keyboard/mt6779-keypad.c

## Purpose
MediaTek MT6779/MT6873 keypad controller driver. It reads hardware bitmap state registers, diffs them against cached state, and reports matrix key changes.

## Important APIs and Data Structures
`struct mt6779_keypad` stores MMIO regmap, input device, clock, dimensions, row/column calculation callback, and a 136-bit cached key state. The regmap configuration uses 32-bit registers and stride. Constants define memory registers, debounce, selection, and single/double key grouping.

## Control Flow
Probe maps MMIO, creates regmap, initializes cached state to released, allocates input, parses matrix properties, debounce, `mediatek,keys-per-group`, and wakeup, builds keymap, programs debounce/row/column selection and double mode, enables clock, requests threaded IRQ, registers input, and initializes wakeup. IRQ bulk-reads five state registers, XORs with cached state, ignores high halfwords, maps changed hardware key numbers to row/col, reports scan/key events, and updates cached state.

## Dependencies
Depends on platform MMIO/IRQ resources, regmap MMIO, clock framework, matrix keypad helpers, firmware properties, and input core.

## Integration Points
Platform driver `mt6779-keypad`, compatible with `mediatek,mt6779-keypad` and `mediatek,mt6873-keypad`.

## Risks
`regmap_bulk_read()` result is not checked in the IRQ handler. Hardware state uses 1 for released and 0 for pressed, which must remain consistent with cached initialization. Double-key grouping changes row/column math and must match firmware keymap.

## Test and Build Signals
Test property bounds, debounce max handling, row/column selection register writes, single and double grouping maps, IRQ bitmap diffs, and wakeup-source initialization.

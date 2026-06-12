# Research: sources/linux/drivers/input/keyboard/stmpe-keypad.c

## Purpose

This file implements the keypad function driver for STMPE MFD devices. It configures STMPE keypad pins, enables the keypad block, reads keypad FIFO bytes, and reports matrix key events through the input subsystem.

## Important APIs/Data Structures

- `struct stmpe_keypad_variant` describes per-chip FIFO behavior, pull-up needs, data byte counts, matrix limits, and usable GPIO masks.
- `struct stmpe_keypad` stores parent `struct stmpe`, input device, selected variant, debounce/scan settings, row/column masks, and keymap.
- `stmpe_keypad_altfunc_init()` maps selected rows/columns to STMPE alternate keypad function and optional pull-ups.
- `stmpe_keypad_chip_init()` validates and programs hardware.
- `stmpe_keypad_irq()` decodes FIFO key data.

## Control Flow

Probe gets the parent STMPE device, selects the variant by part number, reads debounce, scan-count, and autorepeat properties, parses matrix dimensions, builds the keymap, sets scan-code capability, derives used row/column masks from non-reserved keymap entries, initializes the chip, requests a threaded IRQ, registers input, and stores driver data. The IRQ handler reads variant-specific FIFO data, skips no-key markers, decodes row, column, release bit, reports scan/key state, and syncs for each valid entry. Remove disables the STMPE keypad block.

## Dependencies

The driver depends on the STMPE MFD core, platform child devices, OF properties, matrix-keypad helpers, threaded IRQs, and input core.

## Integration Points

It integrates as platform driver `stmpe-keypad`, controlled by the parent STMPE device. Firmware supplies generic matrix keymap properties plus `debounce-interval`, `st,scan-count`, and `st,no-autorepeat`.

## Risks

Variant limits and GPIO masks must match the parent part number. Invalid debounce or scan-count values reject probe. FIFO decoding assumes the keymap row shift and hardware encoding remain aligned.

## Test/Build Signals

Signals include STMPE block enable success, alternate-function programming, pull-up writes on STMPE24xx variants, IRQ reads from FIFO registers, EV_MSC scan events, and block disable on remove.

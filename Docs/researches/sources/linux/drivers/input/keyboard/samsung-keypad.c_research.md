# Research: sources/linux/drivers/input/keyboard/samsung-keypad.c

## Purpose

This file implements the Samsung S3C/S5P keypad controller driver. It scans a row/column matrix through MMIO registers, reports changed keys, supports device-tree and platform keymaps, and manages runtime/system power transitions.

## Important APIs/Data Structures

- `struct samsung_keypad` contains chip variant data, input device, platform device, clock, MMIO base, wait queue, stop/wake flags, dimensions, cached row state, and flexible keycode storage.
- `struct samsung_chip_info` supplies the variant-specific column register shift.
- `samsung_keypad_scan()` drives each column and reads row state.
- `samsung_keypad_report()` compares new state with cached state and reports scan/key events.
- `samsung_keypad_parse_dt()` creates platform-style keymap data from child nodes.

## Control Flow

Probe obtains platform data or parses DT, validates dimensions, configures optional GPIOs, allocates variable-sized state, maps registers, gets a prepared clock, selects chip variant data, builds the keymap, requests a threaded IRQ, enables wakeup/runtime PM, and registers the input device. `open` starts scanning by enabling the clock and interrupt bits; `close` stops the IRQ thread, disables interrupts, clears pending status, and disables the clock. The threaded IRQ repeatedly scans and reports while keys remain down, waiting briefly between scans to catch releases. Runtime PM toggles wakeup bits and clock; system sleep stops active devices and configures wake.

## Dependencies

The driver depends on platform/OF data, MMIO resources, a keypad clock, input matrix helpers, wait queues, runtime PM, and Samsung keypad register semantics.

## Integration Points

It binds to `samsung,s3c6410-keypad`, `samsung,s5pv210-keypad`, and platform IDs. Keymaps come from platform data or DT child nodes with row, column, and `linux,code`.

## Risks

DT parsing manually builds keymap entries and depends on valid child properties. The IRQ thread polls while any key is down, so stop/wakeup synchronization matters. Variant column shifts must match hardware or scans will drive the wrong pins.

## Test/Build Signals

Signals include successful keymap construction, IRQ request, runtime PM enablement, EV_MSC scan events, autorepeat configuration, and suspend/resume wake behavior on configured wakeup-capable boards.

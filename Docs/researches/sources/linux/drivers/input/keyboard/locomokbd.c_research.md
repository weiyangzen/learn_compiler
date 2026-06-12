# Research: sources/linux/drivers/input/keyboard/locomokbd.c

## Purpose
Keyboard driver for LoCoMo-based Sharp Zaurus devices. It scans a 16x8 matrix and reports normal keys plus a long-press suspend event on the Cancel/ESC key.

## Important APIs and Data Structures
`struct locomokbd` stores the keycode table, input device, physical name, LoCoMo MMIO base, spinlock, release-detection timer, and suspend key counters. Helper functions program LoCoMo keyboard scan/interrupt registers.

## Control Flow
Driver init registers a `locomo_driver`. Probe allocates state/input, claims the memory region, sets up the timer, requests IRQ, copies keymap, and registers input. Open enables keyboard interrupts; close disables them. The IRQ acknowledges LoCoMo keyboard interrupt, waits for chatter delay, and scans. Scanning charges all lines, activates each column, reads rows, reports every key state, counts pressed keys, and reschedules the timer while any key is held.

## Dependencies
Depends on LoCoMo bus APIs and register definitions, ARM platform headers, timers, spinlocks, input core, and direct memory region management.

## Integration Points
Registers for `LOCOMO_DEVID_KEYBOARD`, exposes `LoCoMo keyboard`, and reports `EV_PWR KEY_SUSPEND` after the ESC/On-Off key is held long enough.

## Risks
The scan reports all keys each pass rather than only changes. Timing and long-press counters depend on `HZ` and `SCAN_INTERVAL`. Manual allocation and region/IRQ cleanup must stay balanced.

## Test and Build Signals
Runtime signals include memory-region claim, IRQ request, timer shutdown on remove, repeated scan while held keys exist, and suspend-event generation only after the long-press threshold.

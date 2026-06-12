# Research: sources/linux/drivers/input/keyboard/spear-keyboard.c

## Purpose

This file implements the ST SPEAr keyboard controller driver. It programs a hardware scanner, reads active row/column pairs from the controller FIFO/status registers, and reports matrix-keypad events to Linux input.

## Important APIs/Data Structures

- `struct spear_kbd` stores the input device, MMIO base, clock, IRQ, scan mode, suspended clock rate, saved mode register, last reported key, keycode matrix, and IRQ wake state.
- `spear_kbd_interrupt()` handles one hardware-reported key event and releases the previously held key.
- `spear_kbd_open()` and `spear_kbd_close()` enable/disable the controller and clock.
- `spear_kbd_suspend()` and `spear_kbd_resume()` save, stop, reprogram, or restore scanning depending on wakeup configuration.

## Control Flow

Probe reads the IRQ, requires the `st,mode` property, reads optional `suspended_rate`, allocates input state, maps registers, obtains a prepared clock, builds a 16x16 matrix keymap from firmware, requests the IRQ, registers the input device, and marks the platform device wake-capable. Opening the input device enables the clock, programs mode, scan rate, key count, and clock frequency, clears status, and starts scanning. The IRQ handler validates data availability, releases the previous key, reads the encoded row/column, reports scan and key press, caches the key, clears interrupt status, and returns.

## Dependencies

The driver uses platform resources, MMIO, a clock, one IRQ, firmware properties, matrix-keypad helpers, and input core.

## Integration Points

It binds to `st,spear300-kbd` with driver name `keyboard`. Firmware supplies `linux,keymap`, `st,mode`, optional `autorepeat`, and optional suspend-rate tuning.

## Risks

The controller reports a single active pair and the driver releases the previous key before each new press, so simultaneous key behavior is limited. Clock rate assumptions are encoded in MHz arithmetic. Suspend reprogramming depends on a valid saved mode register.

## Test/Build Signals

Signals include valid matrix keymap creation, clock enable success on open, IRQ status with `STATUS_DATA_AVAIL`, EV_MSC scan events, key release of the previous cached key, and wake IRQ enablement during suspend.

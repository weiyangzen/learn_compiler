# Research: sources/linux/drivers/input/keyboard/twl4030_keypad.c

## Purpose

This file implements the keypad controller driver for TWL4030-family MFD chips. It programs the always-on keypad block, reads the decoded matrix state over TWL I2C helpers, filters ghosting, and reports key events.

## Important APIs/Data Structures

- `struct twl4030_keypad` stores expanded keymap, previous row state, row/column counts, IRQ, debug device, and input device.
- `twl4030_kpread()` and `twl4030_kpwrite_u8()` wrap TWL keypad module I2C accesses.
- `twl4030_col_xlate()` handles rows tied to ground by mapping all-column-active rows to an extra column.
- `twl4030_kp_scan()` compares state and reports events, optionally releasing all keys.
- `twl4030_kp_program()` configures debounce, timeout, edge detection, SIH behavior, and initial state.

## Control Flow

Probe allocates state and input, parses matrix dimensions, validates 8x8 limits, gets IRQ, builds a keymap with an extra column-sized row shift, registers input, programs keypad hardware, requests a threaded IRQ, and unmasks keypad/timeout interrupts. The IRQ handler reads and clears `KEYP_ISR1`; if keypress status is present it scans hardware state, otherwise it releases all keys. Scanning reads row bytes, translates column state, rejects ghost states, reports changed row/column scan codes and key states, caches new state, and syncs.

## Dependencies

The driver depends on the TWL MFD I2C accessors, platform child device resources, matrix-keypad helpers, OF match support, threaded IRQs, and input core.

## Integration Points

It binds to platform driver `twl4030_keypad` and OF compatible `ti,twl4030-keypad`. Firmware supplies generic matrix dimensions and `linux,keymap`.

## Risks

Input is registered before hardware programming and IRQ request, so later failures leave devm cleanup to unwind but may expose partial registration briefly. Ghost filtering drops scan updates entirely when detected. The extra ground-column mapping expands keymap semantics beyond the physical column count.

## Test/Build Signals

Signals include TWL register programming success, initial matrix read, unmasked KP/TO interrupts, EV_MSC scan events for normal and ground-tied rows, ghost-filter suppression, and release-all behavior on timeout or read errors.

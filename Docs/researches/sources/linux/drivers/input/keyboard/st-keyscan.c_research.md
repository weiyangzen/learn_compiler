# Research: sources/linux/drivers/input/keyboard/st-keyscan.c

## Purpose

This file implements the STMicroelectronics keyscan platform driver. It configures a compact hardware matrix scanner, reads the matrix-state register on interrupts, and reports changed key states.

## Important APIs/Data Structures

- `struct st_keyscan` stores MMIO base, IRQ, clock, input device, previous 16-bit state, row/column counts, and debounce interval.
- `keypad_matrix_key_parse_dt()` reads generic matrix dimensions and `st,debounce-us`.
- `keyscan_start()` programs debounce cycles, matrix dimensions, and enables scanning.
- `keyscan_isr()` compares the current 16-bit matrix state against `last_state`.

## Control Flow

Probe requires DT data, allocates state and input device, parses matrix dimensions, builds the keymap, maps registers, gets a clock, briefly enables it to stop the controller into a known state, requests the IRQ, registers input, stores platform data, and marks the device wake-capable. Input open starts the scanner; close stops it. The IRQ handler reads `KEYSCAN_MATRIX_STATE_OFF`, computes changed bits, reports each changed key using the input keycode array, updates `last_state`, and syncs. Suspend either enables IRQ wake or stops an active scanner; resume disables IRQ wake or restarts active scanning.

## Dependencies

The driver depends on OF, platform MMIO/IRQ resources, a clock, matrix-keypad helpers, and Linux input core.

## Integration Points

It binds to `st,sti-keyscan`, consumes `keypad,num-rows`, `keypad,num-columns`, `linux,keymap`, and optional `st,debounce-us`, and exposes a host-bus input device.

## Risks

The hardware state is masked to 16 bits, so dimensions beyond the intended small matrix would not be represented. Debounce programming multiplies microseconds by clock MHz, so invalid clock rates or oversized debounce values can produce poor timing. Probe's early clock enable followed by `keyscan_stop()` must match clock state expectations.

## Test/Build Signals

Signals include successful DT parsing, keymap construction, clock access, input registration, keyscan IRQs, per-bit press/release reporting, and suspend/resume wake behavior.

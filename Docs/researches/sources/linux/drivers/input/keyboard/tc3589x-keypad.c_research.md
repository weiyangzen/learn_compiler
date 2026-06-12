# Research: sources/linux/drivers/input/keyboard/tc3589x-keypad.c

## Purpose

This file implements the keypad child driver for Toshiba TC3589x MFD devices. It configures the TC35893 keypad block, drains the event FIFO on interrupts, and reports matrix key events.

## Important APIs/Data Structures

- `struct tc3589x_keypad_platform_data` describes rows, columns, debounce, settle time, IRQ type, wakeup, autorepeat, and keymap data.
- `struct tc_keypad` stores parent TC3589x, input device, platform data, dimensions, keymap pointer, and stopped state.
- `tc3589x_keypad_of_probe()` builds platform data from DT.
- `tc3589x_keypad_enable()`, `tc3589x_keypad_disable()`, and `tc3589x_keypad_init_key_hardware()` control hardware state.
- `tc3589x_keypad_irq()` decodes FIFO event bytes.

## Control Flow

Probe parses DT, gets the IRQ, allocates state and input, builds a matrix keymap, disables hardware into a known state, requests a threaded IRQ, registers input, and initializes wakeup capability. Input open enables the keypad block and clock, enables interrupts, then programs matrix size, dedicated-key disabling, settle/debounce time, GPIO mode, and pull-ups. The IRQ handler reads up to eight FIFO entries, skips empty/clear markers, decodes row, column, and release bit, reports scan/key events, clears IRQ status, and reenables event interrupts. Suspend disables non-wakeup devices or enables IRQ wake; resume reverses that state.

## Dependencies

The driver depends on the TC3589x MFD core, platform child resources, matrix-keypad helpers, OF parsing, threaded IRQs, and input core.

## Integration Points

It registers as platform driver `tc3589x-keypad`. DT must provide keypad row/column counts and `linux,keymap`; optional properties control autorepeat, wakeup, and debounce delay.

## Risks

The local platform-data structure has a `keymap_data` pointer, but DT parsing only validates `linux,keymap` and the keymap helper later reads firmware directly. Resume returns early when `keypad_stopped` is false, so stopped-state semantics are important. FIFO overflow/loss interrupts are only cleared/reenabled, not surfaced to userspace.

## Test/Build Signals

Signals include TC3589x register write success, keymap creation, IRQ FIFO drain events, scan codes, open/close hardware enable transitions, and wake IRQ behavior during suspend.

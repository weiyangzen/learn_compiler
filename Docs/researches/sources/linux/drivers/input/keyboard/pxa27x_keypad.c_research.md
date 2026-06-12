# Research: sources/linux/drivers/input/keyboard/pxa27x_keypad.c

## Purpose

This file implements the platform input driver for the PXA27x keypad controller. It supports matrix keys, direct keys, and up to two rotary encoders, translating keypad controller register state into Linux input key, relative, and scan-code events.

## Important APIs/Data Structures

- `struct pxa27x_keypad` stores the clock, MMIO base, IRQ, matrix dimensions, direct-key configuration, debounce interval, keycode table, previous key states, and rotary encoder descriptors.
- `struct pxa27x_keypad_rotary` describes either relative-axis rotary reporting or synthetic key press/release reporting.
- `pxa27x_keypad_parse_properties()` consumes generic matrix-keypad properties plus Marvell-specific direct-key, rotary, and debounce properties.
- `pxa27x_keypad_scan_matrix()`, `pxa27x_keypad_scan_direct()`, and `pxa27x_keypad_scan_rotary()` are the event conversion paths.

## Control Flow

`pxa27x_keypad_probe()` allocates driver state and an input device, maps registers, gets the keypad clock, builds keymaps, requests the IRQ, registers the input device, and enables wakeup. The input `open` callback enables the clock and calls `pxa27x_keypad_config()` to program matrix scan, direct key, rotary, and debounce registers. The IRQ handler reads `KPC`, dispatches direct or matrix scans, and each scan compares hardware state against cached state before reporting changed keys. Suspend either leaves the clock running for wakeup or disables it, while resume restores IRQ wake or reconfigures active devices.

## Dependencies

The driver depends on platform resources, an MMIO register block, a clock, an IRQ, Linux input core, generic matrix-keypad helpers, firmware properties, and PXA keypad register semantics.

## Integration Points

It binds to `marvell,pxa27x-keypad` or platform alias `pxa27x-keypad`. Board data is expressed through `keypad,num-rows`, `keypad,num-columns`, `linux,keymap`, `marvell,direct-key-*`, `marvell,rotary*`, and `marvell,debounce-interval`. Userspace receives standard evdev events.

## Risks

Rotary scanning currently loops over both encoders but calls `report_rotary_event(keypad, 0, ...)`, so encoder index handling is a sensitive area. Incorrect row/column sizes, direct-key masks, or active-low settings can misreport keys. Clock lifetime during suspend is tied to wakeup configuration, so PM changes can break wake detection.

## Test/Build Signals

Build coverage comes from compiling the platform driver with matrix-keypad helpers. Runtime signals include successful input device registration, IRQ delivery, scan-code events for matrix/direct keys, relative or key events for rotary movement, and wake-from-suspend behavior when wakeup is enabled.

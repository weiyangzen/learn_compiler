# Research: sources/linux/drivers/input/keyboard/sh_keysc.c

## Purpose

This file implements the SuperH KEYSC platform keypad driver. It drives KEYOUT lines, samples KEYIN lines, debounces through repeated scans, and reports platform-provided keycodes through the input subsystem.

## Important APIs/Data Structures

- `sh_keysc_mode[]` maps platform modes to controller configuration and row/column counts.
- `struct sh_keysc_priv` stores the MMIO base, last key bitmap, input device, and copied `struct sh_keysc_info` platform data.
- `sh_keysc_read()` and `sh_keysc_write()` perform 16-bit register access.
- `sh_keysc_isr()` performs the full scan and state transition reporting.

## Control Flow

Probe requires platform data, maps I/O memory, allocates state and an input device, copies key configuration, requests a threaded IRQ, sets key bits, registers the input device, enables runtime PM, programs `KYCR1`, enters level interrupt mode, and marks the device wake-capable. The IRQ handler disables KEYSC IRQ generation, drives each output low in turn, reads input bits after the configured delay, accumulates stable press/release state across loops while hardware reports pending status, and reports differences from `last_keys`. Remove disables IRQs, unregisters input, frees IRQ/MMIO, disables runtime PM, and frees state. Sleep toggles wake support or runtime power.

## Dependencies

The file depends on platform data from `<linux/input/sh_keysc.h>`, MMIO resources, one IRQ, bitmap helpers, runtime PM, and Linux input core.

## Integration Points

It registers as platform driver `sh_keysc`; board code must provide `sh_keysc_info` with mode, timing, delay, and keycode array. Userspace receives a host-bus keyboard device.

## Risks

There is no DT parser, so missing or wrong platform data prevents operation. Timing fields directly affect scan stability. Manual allocation and unwind paths require careful error handling compared with devm-managed drivers.

## Test/Build Signals

Signals include successful platform-data validation, key bit registration, IRQ delivery, debug scan bitmaps, correct press/release transitions, and suspend/resume behavior with wakeup enabled and disabled.

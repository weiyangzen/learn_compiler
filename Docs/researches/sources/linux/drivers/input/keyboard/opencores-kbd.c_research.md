# Research: sources/linux/drivers/input/keyboard/opencores-kbd.c

## Purpose
Simple platform driver for the OpenCores keyboard controller. It reads one encoded byte per interrupt and reports direct Linux keycode events.

## Important APIs and Data Structures
`struct opencores_kbd` stores input device, MMIO address, IRQ, and a 128-entry keycode table. The keycode table is initialized so scancodes match Linux `KEY_*` values directly.

## Control Flow
Probe obtains IRQ, allocates state/input, maps the MMIO resource, initializes input identity and keycode table, requests a rising-edge IRQ, and registers input. The ISR reads one byte from the controller; low 7 bits are the keycode and bit 7 indicates release. It reports the key and syncs.

## Dependencies
Depends on platform MMIO/IRQ resources, input core, and the OpenCores controller's direct keycode byte format.

## Integration Points
Platform driver `opencores-kbd`; exposes an input device at `opencores-kbd/input0`.

## Risks
There is no `MSC_SCAN` reporting and no translation beyond identity mapping. The ISR does not validate reserved/out-of-range values beyond the 7-bit mask. It reads only one byte per interrupt, so event queueing depends on the controller design.

## Test and Build Signals
Runtime validation includes MMIO mapping, IRQ acquisition, direct byte press/release decoding, and verifying that OpenCores scancodes really match Linux keycode numbers.

# Research: sources/linux/drivers/input/misc/cobalt_btns.c

## Purpose
This file implements a polled MMIO button driver for Cobalt systems. It reads a memory-mapped status register, debounces button presses with a counter threshold, and reports navigation and system keys through the input subsystem.

## Important APIs and Data Structures
`cobalt_map` maps status bits to Linux keycodes, including restart, directional keys, enter, and select. `struct buttons_dev` stores a mutable keymap, per-key debounce counters, and the mapped register base.

The key functions are `handle_buttons()` and `cobalt_buttons_probe()`.

## Control Flow
Probe obtains the memory resource, maps it, copies the keymap, allocates an input device, sets keycode metadata and capabilities, installs a polling handler with a 30 ms interval, and registers the device.

Each poll reads the register, inverts and shifts the high status byte, increments counters while bits remain asserted, reports a press when a counter reaches three consecutive polls, reports release when a previously pressed key deasserts, and resets the counter.

## Dependencies
The driver depends on platform device resources, MMIO mapping, input polling, and Linux input event reporting.

## Integration Points
It binds to platform device name `Cobalt buttons` and module alias `platform:Cobalt buttons`. Userspace sees an input device named `Cobalt buttons` with `MSC_SCAN` and EV_KEY events.

## Risks
The driver uses `devm_ioremap()` rather than an exclusive managed resource helper, so resource reservation depends on platform setup. Debounce is fixed at three polls and 30 ms. It sets key bits for all map entries then clears `KEY_RESERVED`; any future reserved entries need the same care.

## Test and Build Signals
Build requires platform MMIO and input polling support. Runtime tests should verify resource mapping, debounced press after three asserted polls, release reporting, `MSC_SCAN` values, and no reports for `KEY_RESERVED`.

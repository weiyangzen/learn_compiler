# Research: sources/linux/drivers/input/misc/sgi_btns.c

## Purpose
SGI Indy/O2 volume-button driver. It polls platform-specific status registers and reports volume up/down keys.

## Important APIs/Data Structures
`struct buttons_dev` stores the keymap and debounce counters. `button_status()` has architecture-specific implementations for `CONFIG_SGI_IP22` and `CONFIG_SGI_IP32`. The keymap maps bit 0 to `KEY_VOLUMEDOWN` and bit 1 to `KEY_VOLUMEUP`.

## Control Flow
Probe creates an input device, installs a mutable keymap, enables `EV_MSC/MSC_SCAN` and key bits, sets polling every 30 ms, and registers input. Each poll reads status, increments per-button counters while active, reports press only after a threshold of three polls, reports release when an active counter clears, and resets counters.

## Dependencies
Depends on SGI platform headers/register mappings, platform device creation, and input polling support.

## Integration Points
Provides standard evdev volume keys from SGI front-panel hardware. The input keymap fields allow normal input keycode handling.

## Risks
Only one architecture-specific `button_status()` must be compiled; unsupported SGI configs would lack it. Polling debounce adds roughly 90 ms press latency. Direct register access assumptions are platform-specific.

## Test/Build Signals
Build signal depends on SGI IP22/IP32 config. Runtime checks are stable press debounce, `MSC_SCAN` emission, correct volume key polarity, and release reporting.

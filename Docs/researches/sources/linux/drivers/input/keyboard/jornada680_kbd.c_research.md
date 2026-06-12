# Research: sources/linux/drivers/input/keyboard/jornada680_kbd.c

## Purpose
Polled keyboard matrix driver for HP Jornada 620/660/680/690 systems. It directly manipulates SuperH port registers to scan the built-in keyboard.

## Important APIs and Data Structures
`struct jornadakbd` stores the input device, keymap, and old/new 18-byte scan buffers. `jornada_scancodes` maps matrix positions to Linux keycodes. Hard-coded port addresses and matrix programming tables drive PD/PE scan lines and read PC/PF plus extra PG/PH data.

## Control Flow
Probe allocates state/input, copies the keymap, registers capabilities, sets up input polling at 50 ms, and registers input. Polling calls `jornada_scan_keyb()` to drive each scan line, read rows, and fill `new_scan`; `jornada_parse_kbd()` diffs old and new buffers, emits `MSC_SCAN` and key events for changed bits, then syncs.

## Dependencies
Depends on architecture raw I/O and delay helpers, platform device registration, input polling, and fixed Jornada hardware register layout.

## Integration Points
Platform driver `jornada680_kbd`; key events enter the input subsystem as `BUS_HOST` device `HP Jornada 680 keyboard`.

## Risks
Direct absolute register addresses make the file board-specific. Timing uses `udelay()` constants. Only the first 128 keymap entries are enabled despite a larger table, and zero entries are reserved.

## Test and Build Signals
Build requires the relevant architecture headers. Runtime validation is polling setup, stable scan diffs, correct `MSC_SCAN` codes, and no false transitions when no key changes occur.

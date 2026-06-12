# Research: sources/linux/drivers/input/keyboard/amikbd.c

## Purpose
This file implements the Amiga keyboard driver for Linux/m68k. It reads CIAA serial keyboard scancodes from an Amiga interrupt, performs the required handshake, reports key events, and optionally initializes console keymaps for Amiga scancode layout.

## Important APIs and Data Structures
- `amikbd_keycode` maps Amiga scancodes below `0x78` to Linux keycodes when `CONFIG_VT` is enabled.
- `amikbd_init_console_keymaps()` rewrites console keymaps during init so virtual terminal translation matches Amiga scancodes.
- `amikbd_messages` maps scancodes `0x78..0x7f` to keyboard controller warning/error messages.
- `amikbd_interrupt()` reads and inverts `ciaa.sdr`, handshakes through `ciaa.cra`, decodes press/release state, and reports input events.
- `amikbd_probe()` allocates and registers the platform input device and requests `IRQ_AMIGA_CIAA_SP`.

## Control Flow
The platform driver probes `amiga-keyboard`, allocates an input device, sets `BUS_AMIGA` identity, enables `EV_KEY` and `EV_REP`, marks scancodes `0..0x77` as key bits, initializes console keymaps if applicable, configures the CIA serial port, requests the CIAA serial-port IRQ, and registers input. On each IRQ, the handler reads the active-low scancode, performs an 85 microsecond handshake, decodes bit 0 as release state, and reports the key. CapsLock is treated as a toggle by sending press then release immediately. Error scancodes print predefined kernel messages.

## Dependencies
The driver depends on Amiga architecture headers and hardware registers, platform devices, input core, interrupt APIs, delay helpers, and optional VT keyboard maps. Kconfig requires `AMIGA`.

## Integration Points
It registers with `module_platform_driver_probe(amikbd_driver, amikbd_probe)` and aliases `platform:amiga-keyboard`. It directly touches Amiga CIAA registers and `IRQ_AMIGA_CIAA_SP`, so it is tightly integrated with the m68k Amiga platform.

## Risks
The interrupt handler performs a busy microsecond delay for hardware handshake. It reports scancodes directly as input key codes while separately adjusting VT keymaps, so changes must preserve the Amiga-specific translation model. CapsLock toggle behavior is special-cased. Error-message indexing assumes scancodes above `0x78` stay within the eight-entry message table.

## Test and Build Signals
Build requires Amiga architecture support and `CONFIG_KEYBOARD_AMIGA`. Runtime validation needs Amiga hardware or an emulator exposing CIAA keyboard interrupts. Signals include successful platform probe, correct key press/release events, CapsLock toggle behavior, VT keymap correctness, and expected warning logs for keyboard error scancodes.

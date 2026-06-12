# Research: sources/linux/drivers/input/keyboard/atakbd.c

## Purpose
This Linux/m68k Atari keyboard driver bridges the Atari low-level keyboard interrupt hook to the Linux input subsystem. Hardware initialization, ACIA interrupt demultiplexing, mouse, joystick, and MIDI handling remain in the Atari architecture code; this file only maps Atari scancodes to key events.

## Important APIs/Data Structures
- `atakbd_keycode[0x73]`: fixed American-layout scancode-to-`KEY_*` table covering main keyboard, arrows, keypad, Help, Undo, and Atari-specific positions.
- `atakbd_dev`: single global `struct input_dev`.
- `atakbd_interrupt(unsigned char scancode, char down)`: hook called by architecture keyboard code to report press/release events.

## Control Flow
`atakbd_init()` checks Atari machine/ST MFP presence, initializes the core Atari keyboard layer with `atari_keyb_init()`, allocates/configures an input device, populates key bits from the static table, registers the device, and stores `atakbd_interrupt` in `atari_input_keyboard_interrupt_hook`.

When the hook is called, scancodes below `0x73` are translated through `atakbd_keycode`, reported with `input_report_key()`, and synchronized. Scancodes outside the keyboard range are logged as likely mouse data. `atakbd_exit()` clears the hook and unregisters the input device.

## Dependencies
- Atari m68k architecture headers and globals: `MACH_IS_ATARI`, `ATARIHW_PRESENT(ST_MFP)`, `atari_keyb_init()`, and `atari_input_keyboard_interrupt_hook`.
- Linux input core and module infrastructure.

## Integration Points
- Registers an input device named `Atari Keyboard` with `BUS_HOST`.
- Receives hardware events through the architecture-level Atari keyboard hook rather than through a platform, serio, or input bus driver.

## Risks
- The keymap is hardcoded to an American layout and has no firmware/platform remap path.
- No check is made for zero/unmapped keycodes before reporting, so unexpected valid-range scancodes can report `KEY_RESERVED`.
- Hook installation after input registration creates a simple global handoff; there is no locking around hook replacement.

## Test/Build Signals
- Build requires Atari m68k architecture support and the Atari keyboard infrastructure.
- Runtime validation is straightforward: module init should register `Atari Keyboard`, normal scancodes should produce EV_KEY/EV_REP events, and unhandled high scancodes should be limited to informational logs.

# Research: sources/linux/arch/m68k/atari/atakeyb.c

## Purpose
Provides the Atari IKBD keyboard/mouse/joystick protocol handler and initialization path.

## Important APIs/Data Structures
Key items are interrupt hook pointers `atari_MIDI_interrupt_hook`, `atari_input_keyboard_interrupt_hook`, `atari_input_mouse_interrupt_hook`, state machine `KEYBOARD_STATE kb_state`, self-test tracking, `atari_keyboard_interrupt()`, `ikbd_write()`, many `ikbd_*` command helpers, and `atari_keyb_init()`.

## Control Flow
The IRQ handler reads ACIA status/data, handles overruns with a resync state, and dispatches bytes through a state machine covering keyboard scancodes, relative/absolute mouse packets, joystick events, clock packets, and self-test data. Initialization resets both ACIAs, configures baud/framing, waits for the interrupt line to settle, enables the IRQ, runs an IKBD self-test, disables mouse/joystick defaults, and marks initialization complete.

## Dependencies
Depends on Atari ACIA/MFP registers, IRQ helpers, optional joystick code, and input-layer callback hooks set elsewhere.

## Integration Points
Built only when `CONFIG_ATARI_KBD_CORE` is enabled. It is the raw protocol backend that higher-level input drivers hook into via exported interrupt callbacks.

## Risks
State recovery after overruns is intentionally heuristic. Busy-wait command writes and init polling can stall if hardware misbehaves. Broken-key self-test handling permanently masks specific scancodes for the session.

## Test/Build Signals
Validation requires real IKBD traffic: key press/release delivery, mouse packet decode, self-test behavior, and clean recovery from overruns.

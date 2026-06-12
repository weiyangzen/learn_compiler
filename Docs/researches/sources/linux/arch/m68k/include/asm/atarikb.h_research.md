# Research: sources/linux/arch/m68k/include/asm/atarikb.h

## Purpose
This header publishes the Atari intelligent keyboard (IKBD) control interface used by mouse, joystick, keyboard, and MIDI-related code.

## Important APIs/Data Structures
The API is entirely function-based: `ikbd_write`, the family of `ikbd_mouse_*` control functions, `ikbd_joystick_*` controls, and `atari_keyb_init`. It also exports three interrupt hook pointers: `atari_MIDI_interrupt_hook`, `atari_input_keyboard_interrupt_hook`, and `atari_input_mouse_interrupt_hook`.

## Control Flow
The expected flow is command-oriented. Callers send configuration commands to the IKBD, enable event streaming or polling modes for mouse/joystick devices, and plug higher-level handlers into the exported interrupt hooks so incoming bytes are dispatched to the right consumer.

## Dependencies
The file relies on implementation code for the IKBD command channel and interrupt demultiplexing. It does not define the underlying transport itself.

## Integration Points
It ties together Atari keyboard initialization, mouse input, joystick input, and MIDI serial support. The hook pointers make it an integration seam between low-level serial/IKBD interrupt code and higher-level input subsystems.

## Risks
Global hook pointers are simple but fragile: they require careful initialization order and make ownership ambiguous if multiple subsystems compete. Because most functions are side-effectful device commands, misuse can change IKBD mode globally.

## Test/Build Signals
Runtime signals include successful keyboard initialization, correct mouse and joystick events, and MIDI interrupt dispatch. Build validation is successful linkage of IKBD and input drivers.

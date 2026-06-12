# Research: sources/linux/drivers/input/serio/hyperv-keyboard.c

## Purpose
`hyperv-keyboard.c` implements the Microsoft Hyper-V synthetic keyboard driver. It negotiates the synthetic keyboard protocol over VMBus and exposes host keystrokes as an `SERIO_8042_XL` serio keyboard stream.

## Important APIs/data structures
Protocol message structures include `synth_kbd_protocol_request`, `synth_kbd_protocol_response`, and `synth_kbd_keystroke`. `struct hv_kbd_dev` stores the Hyper-V device, serio port, protocol request/response buffers, completion, lock, and `started` flag. The VMBus ID table matches `HV_KBD_GUID`.

## Control flow
Probe allocates `hv_kbd_dev` and `struct serio`, opens the VMBus channel, negotiates protocol version 1.0 with `hv_kbd_connect_to_vsp()`, registers the serio port, and enables device wakeup. The channel callback iterates VMBus packets, validates in-band messages, and dispatches protocol responses or keyboard events. Event messages generate optional `0xe0`/`0xe1` prefixes, add the XT release bit on break, and call `serio_interrupt()` while the port is started.

## Dependencies
The driver depends on Hyper-V VMBus APIs, completions, spinlocks, power-management wake events, and the serio core. It does not use physical i8042 registers.

## Integration points
Upper input drivers see a normal translated 8042-style keyboard serio port. Hyper-V core invokes probe/remove/suspend/resume via `struct hv_driver`. PM wakeup is tied to key-down events to avoid immediate wake from key release.

## Risks
The host is partly trusted but packet sizes and message types are still validated. The channel is closed on suspend and reopened/re-negotiated on resume, so resume failures can remove keyboard input. The `started` flag protects against delivering bytes after serio stop, but packet processing still occurs.

## Test/build signals
Build requires Hyper-V and serio support. Runtime signals include successful VMBus driver registration, protocol acceptance, creation of a serio port named after the Hyper-V device, key events flowing into the input stack, and no illegal packet/protocol response logs.

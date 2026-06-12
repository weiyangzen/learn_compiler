# Research: sources/linux/drivers/input/mouse/alps.c

## Purpose
`alps.c` implements ALPS PS/2 touchpad and DualPoint support as a `psmouse` protocol subdriver. It identifies many ALPS protocol generations, initializes hardware modes, decodes packet formats, reports touchpad multitouch or semi-multitouch events, and optionally exposes a separate pointing-stick or pass-through PS/2 mouse input device.

## Important APIs/Data Structures
- `alps_detect()` and `alps_init()` are the exported entry points used by the PS/2 mouse core.
- `struct alps_model_info`, `struct alps_protocol_info`, and protocol tables select packet masks, version IDs, and feature flags.
- `struct alps_data` stores protocol callbacks, dimensions, firmware IDs, input devices, decoded fields, timer state, and work for delayed pass-through registration.
- `struct alps_fields` holds normalized packet fields before reporting to the input layer.
- Protocol-specific callback families include `alps_process_packet_*`, `alps_decode_*`, `alps_hw_init_*`, and `alps_set_abs_params_*`.

## Control Flow
Detection runs report-command probes (`E6`, `E7`, `EC`) in `alps_identify()`, rejects ALPS CS19 trackpoint-only devices, resets the device, allocates `alps_data`, and stores protocol state via `alps_set_protocol()`. Initialization runs the selected `hw_init` callback, converts the primary `psmouse->dev` from relative to absolute touchpad reporting, sets event capabilities, registers a secondary trackstick device when needed, and installs `alps_process_byte()` as the byte protocol handler.

Packet handling validates first bytes and protocol-specific packet shape, handles bare or interleaved PS/2 packets, then dispatches full packets to a selected protocol processor. The processor decodes packet bytes into `alps_fields`, reports buttons, MT slots, pressure, wheel, and trackstick data, and syncs input devices. A timer flush path handles ambiguous interleaved packets.

## Dependencies
The file depends on the PS/2 mouse framework (`struct psmouse`, `ps2_command`, `psmouse_reset`, `psmouse_report_standard_motion`), serio receive pausing, Linux input and multitouch APIs, DMI quirks, timers, workqueues, and constants from `alps.h`. It is built into `psmouse.o` only when `CONFIG_MOUSE_PS2_ALPS` is selected.

## Integration Points
The main integration is with `psmouse-base`, which calls `alps_detect()` and later `alps_init()`. The input subsystem receives one primary touchpad device and, for DualPoint hardware, a second pointing-stick input device. Pass-through or interleaved PS/2 traffic may create a delayed generic PS/2 mouse device. `alps.h` provides the shared structures and public prototypes.

## Risks
The driver contains many protocol-specific bit layouts, so packet validation and coordinate decoding are high-risk areas. Interleaved pass-through packets are ambiguous and can cause cursor jumps or resynchronization problems. Hardware init uses magic command sequences, and unsupported or misdetected firmware can leave devices in non-operational states. Dual-device lifetime must coordinate timers, work, and input unregister paths.

## Test/Build Signals
Build coverage requires `psmouse` with `CONFIG_MOUSE_PS2_ALPS`. Runtime signals include successful ALPS detection logs, proper model naming (`GlidePoint` or `DualPoint TouchPad`), stable `ABS_*` and `ABS_MT_*` reporting, correct secondary trackstick registration where applicable, and reconnect behavior after reset or suspend. Warnings about refused packets, unsupported V9 touchpads, or failed hardware initialization indicate important regressions.

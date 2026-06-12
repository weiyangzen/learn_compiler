# Research: sources/linux/drivers/input/mouse/alps.h

## Purpose
`alps.h` defines the protocol constants, packet extraction macros, core state structures, and public PS/2 mouse hooks for the ALPS touchpad driver implemented in `alps.c`.

## Important APIs/Data Structures
- Protocol constants `ALPS_PROTO_V1` through `ALPS_PROTO_V9` identify supported ALPS packet families.
- SS4 and V7 enums plus macros decode packet IDs, buttons, coordinates, pressure, and trackstick deltas.
- `struct alps_protocol_info` and `struct alps_model_info` describe device identification and protocol selection.
- `struct alps_nibble_commands` models command-mode register-address/data encoding.
- `struct alps_fields` is the normalized decoded packet representation.
- `struct alps_data` is the per-device private state used by `alps.c`.
- Public prototypes are `alps_detect(struct psmouse *, bool)` and `alps_init(struct psmouse *)`.

## Control Flow
The header has no runtime control flow. It shapes the runtime dispatch in `alps.c` by storing function pointers in `struct alps_data` for hardware initialization, packet processing, field decoding, and input parameter setup.

## Dependencies
The header includes `<linux/input/mt.h>` for `struct input_mt_pos` and assumes PS/2 mouse declarations are visible to the users of `alps_detect()` and `alps_init()`. Its packet macros are tightly coupled to the byte layouts parsed in `alps.c`.

## Integration Points
`alps.c` consumes nearly every declaration in this header. The PS/2 mouse core integrates through the exported prototypes. Input multitouch integration depends on `MAX_TOUCHES`, `struct alps_fields::mt`, and the protocol-specific coordinate macros.

## Risks
Header macros directly encode packet bitfields, so off-by-one shifts or masks produce bad coordinates or button states across many call sites. `struct alps_data` includes lifecycle-sensitive members such as secondary devices, timer, work item, and callback pointers, so layout or semantic changes must match `alps.c`.

## Test/Build Signals
A successful `CONFIG_MOUSE_PS2_ALPS` build validates that `alps.c` and this header agree on structures, enums, and prototypes. Runtime input-event correctness for ALPS V7/V8/SS4 devices is the practical signal that packet macros still match hardware protocol data.

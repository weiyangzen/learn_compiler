# Research: sources/linux/drivers/input/joystick/magellan.c

## Purpose
This serio driver supports LogiCad3D Magellan and SpaceMouse 6-degree-of-freedom serial controllers. It parses carriage-return-terminated packets and reports six absolute axes plus nine buttons.

## Important APIs/data structures
`struct magellan` stores the input device, packet index, packet buffer, and physical path. `magellan_axes[]` maps six DOF channels to ABS codes, and `magellan_buttons[]` maps button bits to BTN_0 through BTN_8. `magellan_crunch_nibbles()` validates and strips encoded nibbles.

## Control flow
`magellan_interrupt()` appends incoming serial bytes until `'\r'`, then calls `magellan_process_packet()` and resets the index. Axis packets start with `d`, must be 25 bytes, and decode six 16-bit nibble values offset by 32768. Button packets start with `k`, must be 4 bytes, and decode a 9-bit button mask. `magellan_connect()` configures axes/buttons, opens serio, and registers input.

## Dependencies
The driver depends on serio RS232 with `SERIO_MAGELLAN`, input core, and the Magellan nibble encoding table.

## Integration points
It registers a `serio_driver` named `magellan` and creates a `BUS_RS232` input device. Serial attachment is external to this file, usually through serio/inputattach plumbing.

## Risks
Malformed or overlong packets are silently dropped. The nibble validator starts from the supplied count and decrements, so callers must pass the last valid index as done here. Axis ranges are fixed to `-360..360`, while decoded packet values can represent a larger raw range if device scaling differs.

## Test/build signals
Build with serio/input support. Runtime tests should feed valid/invalid `d` and `k` packets, verify resync on carriage return, confirm six ABS axes and nine buttons are exposed, and check disconnect closes serio before unregistering input.

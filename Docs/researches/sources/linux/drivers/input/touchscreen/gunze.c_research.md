# Research: sources/linux/drivers/input/touchscreen/gunze.c

## Purpose
`gunze.c` is a serio RS232 driver for Gunze AHL-51S touchscreens. It decodes fixed-length ASCII packets and reports single-touch absolute coordinates plus `BTN_TOUCH`.

## Important APIs/Data Structures
`struct gunze` stores the serio port, input device, packet index, 10-byte packet buffer, and physical path. Core functions are `gunze_interrupt()`, `gunze_process_packet()`, `gunze_connect()`, and `gunze_disconnect()`.

## Control Flow
The serio interrupt appends bytes until carriage return. On `'\r'`, `gunze_process_packet()` validates packet length, comma position, and leading status byte (`T` for touch, `R` for release). It parses decimal X from bytes after the first character, parses Y after the comma, inverts Y as `1024 - value`, reports coordinates, reports touch state, and syncs input. Connect allocates state/input, sets RS232 IDs and ABS ranges, opens serio, and registers input. Disconnect unregisters input, closes serio, clears driver data, and frees state.

## Dependencies
It depends on serio, input core, slab allocation, and standard module infrastructure.

## Integration Points
The serio device table matches `SERIO_RS232` with `SERIO_GUNZE`; users typically bind such serial protocols through serio/inputattach style plumbing. The input device is named `Gunze AHL-51S TouchScreen`.

## Risks
Packet parsing is minimal and ASCII-specific. Bad packets are logged and dropped. Coordinates are parsed with `simple_strtoul()` without checking all delimiters beyond the comma and first byte. The fixed 10-byte packet size must match the device protocol.

## Test/Build Signals
`module_serio_driver()` and `MODULE_DEVICE_TABLE(serio, ...)` are the build/autoload signals. Runtime test signals are successful serio open/input registration and warnings for bad packets.

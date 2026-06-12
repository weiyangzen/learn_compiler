# Research: sources/linux/drivers/input/joystick/guillemot.c

## Purpose
This gameport driver supports Guillemot Digital Interface Protocol joysticks, currently represented by the Guillemot Pad type. It reads fixed-length packets, validates framing bytes, identifies the device type, and reports axes, hat, and buttons.

## Important APIs/data structures
`struct guillemot_type` describes supported IDs, ABS maps, button maps, hat presence, and names. `struct guillemot` stores the gameport, input device, read counters, selected type, packet length, and physical path. `guillemot_read_packet()` is the raw bit sampler.

## Control flow
`guillemot_connect()` allocates state/input, opens raw gameport mode, reads a 17-byte packet, validates header `0x55` and trailer `0xaa`, matches the type by `data[11]`, configures capabilities, and registers input. `guillemot_poll()` repeats the packet read, reports six possible axes, hat direction, and buttons, then syncs. Open/close start and stop polling.

## Dependencies
The implementation depends on the gameport subsystem, local IRQ masking for packet timing, delay helpers, and the input core.

## Integration points
The module registers gameport driver `guillemot`. Input devices use `BUS_GAMEPORT`, Guillemot vendor ID, device type ID, version bytes from the packet, and a gameport-derived physical path.

## Risks
Only one type table entry is supported; unknown IDs are rejected. The hat lookup indexes a 16-entry table directly with `data[4] >> 4`, which matches the packet nibble size but assumes valid framing implies valid hat values. Disconnect logging appears to print read and bad counters in a confusing order.

## Test/build signals
Build with gameport/input support. Runtime signals include valid packet framing on probe, recognized ID, stable polling with low bad count, expected ABS ranges `0..255`, and hat/button reports matching physical controls.

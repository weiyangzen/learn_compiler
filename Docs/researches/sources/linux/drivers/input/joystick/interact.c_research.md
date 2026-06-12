# Research: sources/linux/drivers/input/joystick/interact.c

## Purpose
This gameport driver supports InterAct digital gamepads/joysticks, specifically HammerHead/FX and ProPad 8 Digital. It probes a multi-line digital packet, identifies the model, and reports model-specific axes and buttons.

## Important APIs/data structures
`struct interact` stores the gameport, input device, type, packet length, counters, and physical path. `struct interact_type` maps device IDs to ABS/button arrays, name, packet length, and count of 8-bit analog axes. `interact_read_packet()` samples three data streams in parallel.

## Control flow
`interact_connect()` allocates state/input, opens raw gameport mode, reads a discovery packet, validates signature words, matches the ID from `data[2]`, configures polling and capabilities, then registers input. `interact_poll()` reads the model-specific packet length, left-aligns data fields, decodes either HammerHead analog/hat/buttons or ProPad digital axes/buttons, and syncs.

## Dependencies
The implementation depends on gameport raw mode, IRQ-disabled sampling, delay/timing helpers, and input core APIs.

## Integration points
It registers a `gameport_driver` named `interact` and creates `BUS_GAMEPORT` devices with vendor `GAMEPORT_ID_VENDOR_INTERACT`. Open/close are simple gameport polling gates.

## Risks
Only two device IDs are recognized. Packet reads have no checksum beyond probe signatures and expected bit count. Axis data is manually shifted based on packet length, so changes to supported packet layouts must preserve alignment assumptions.

## Test/build signals
Build with gameport/input support. Runtime confidence requires recognized discovery packet, correct model name, stable read count with low `bads`, expected 0..255 ranges for analog axes, and correct ProPad digital axis signs.

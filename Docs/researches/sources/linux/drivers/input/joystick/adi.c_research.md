# Research: sources/linux/drivers/input/joystick/adi.c

## Purpose
This is a gameport driver for Logitech ADI digital joysticks, wheels, gamepads, and related devices. It identifies up to two devices on one gameport, initializes them into digital mode, decodes proprietary bit packets, and reports axes, hats, and buttons through the input subsystem.

## Important APIs/data structures
`struct adi_port` is the per-gameport container with two `struct adi` slots, read counters, and the `gameport` pointer. `struct adi` stores packet buffers, decoded ID/capability counts, axis/button maps, names, and the input device. Static tables map Logitech IDs to `ABS_*` and `BTN_*` codes. Core APIs include `gameport_open()`, `gameport_set_poll_handler()`, `gameport_start_polling()`, and `input_register_device()`.

## Control flow
`adi_connect()` opens the gameport raw, sends the digital initialization trigger sequence, reads an ID packet, merges two-stream packets when needed, decodes capabilities with `adi_id_decode()`, allocates input devices, calibrates centers, and registers valid devices. Polling calls `adi_poll()`, which reads a packet with interrupts disabled in `adi_read_packet()`, optionally moves split bits, and decodes axes/buttons/hats in `adi_decode()`. Input open/close start and stop gameport polling.

## Dependencies
The implementation depends on the legacy `gameport` subsystem, IRQ-disabled timing loops, `jiffies`/delay helpers, and the input core. It uses Logitech gameport vendor IDs and assumes the ADI packet layouts described by the static tables.

## Integration points
The file registers a `gameport_driver` named `adi`. It creates `BUS_GAMEPORT` input devices with physical paths derived from `gameport->phys`. Force-feedback is not handled here; the integration surface is regular joystick events and gameport hotplug callbacks.

## Risks
Packet decoding is timing-sensitive and can fail on slow or virtualized hardware. Capability parsing trusts the device-reported button/axis counts enough to index static maps, so unusual IDs may be unsupported. Some handling is hard-coded for specific IDs such as ThunderPad Digital and WingMan GamePad pad nibbles.

## Test/build signals
Compile with gameport and joystick input support. Runtime confidence comes from successful `adi_connect()` registration, stable `bad` read counts, expected device names, centered ABS ranges after `adi_init_center()`, and correct polling start/stop on evdev open/close.

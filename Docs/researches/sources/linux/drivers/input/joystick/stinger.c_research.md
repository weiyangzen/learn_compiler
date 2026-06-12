# Research: sources/linux/drivers/input/joystick/stinger.c

## Purpose
This file implements a Gravis Stinger RS-232 gamepad driver. It buffers fixed four-byte serial packets and reports digital buttons plus two absolute axes through the input subsystem.

## Important APIs and Data Structures
- `struct stinger` holds the input device, packet index, eight-byte buffer, and physical path.
- `stinger_process_packet()` extracts ten buttons and X/Y axes from a four-byte packet.
- `stinger_interrupt()` appends incoming serio bytes until four bytes are available, then processes and resets the index.
- `stinger_connect()` and `stinger_disconnect()` manage serio and input-device lifetime.

## Control Flow
The serio core matches `SERIO_STINGER` and calls `stinger_connect()`. The driver allocates state and an input device, advertises `EV_KEY` and `EV_ABS`, configures X/Y ranges `-64..64`, opens the serio port, and registers the input device. Each interrupt stores one byte; when four bytes have arrived, the packet is decoded, events are synchronized, and the buffer index returns to zero.

## Dependencies
The driver depends on serio, input, module, kernel, and slab APIs. It uses `BUS_RS232` identifiers and `SERIO_STINGER` as the vendor field.

## Integration Points
It registers through `module_serio_driver(stinger_drv)`. The input device name is `Gravis Stinger`, with buttons `BTN_A/B/C/X/Y/Z/TL/TR/SELECT/START` and absolute axes `ABS_X` and `ABS_Y`.

## Risks
There is no explicit packet sync marker or checksum, so any dropped or inserted byte can permanently offset four-byte framing until the stream happens to realign. The driver assumes packets are always exactly four bytes despite an eight-byte buffer. Axis sign/magnitude decoding depends on specific bits in `data[0]`, `data[1]`, and `data[2]`.

## Test and Build Signals
Build requires serio and input support. Runtime tests should inject four-byte packets and verify button bits, X/Y sign handling, and behavior after byte loss. A successful probe shows a registered `Gravis Stinger` device and observable events in input tools.

# Research: sources/linux/drivers/input/touchscreen/penmount.c

## Purpose

This file implements a serio driver for PenMount serial touchscreens. It supports single-touch PenMount 9000/6000 packet formats and multitouch PenMount 3000/6250 formats with input-mt slot reporting.

## Important APIs/Data Structures

- `struct pm` stores the input device, serio port, packet buffer/index, packet size, contact limit, per-slot state, and selected parser callback.
- `struct mt_slot` stores X/Y and active state for each multitouch slot.
- `pm_checkpacket()` verifies 6-byte packet checksums.
- `pm_parse_9000()`, `pm_parse_6000()`, `pm_parse_3000()`, and `pm_parse_6250()` decode model-specific packets.
- `pm_mtevent()` emits all multitouch slots and pointer emulation.

## Control Flow

The serio core calls connect for RS232 PenMount devices. Connect allocates state and input, chooses packet size/parser/product/ranges based on `serio->id.id`, initializes MT slots for multitouch models, opens the serio port, and registers input. Each received byte is stored and passed to the selected parser. Once a parser sees a complete valid packet, it reports coordinates and touch state or updates a slot and emits an MT frame. Disconnect closes serio, unregisters input, frees state, and clears driver data.

## Dependencies

The driver depends on serio, input core, input-mt helpers, RS232 protocol ID `SERIO_PENMOUNT`, and model IDs carried in the serio device ID.

## Integration Points

It binds to `SERIO_RS232` / `SERIO_PENMOUNT`. Product selection is based on serio ID: default/0 for 9000, 1 for 6000, 2 for 3000, and 3 for 6250. Userspace receives either a classic single-touch device or a direct multitouch input device with pointer emulation.

## Risks

Packet synchronization is parser-specific and minimal; invalid headers may leave the index progressing until reset by packet length. Multitouch slot numbers are taken from low packet bits and must stay within configured contact limits. Checksum validation only covers 6-byte formats, while 9000 packets rely on status bits. Disconnect order differs from some serio drivers because input is unregistered after closing the port.

## Test/Build Signals

Build requires serio and input-mt support. Runtime tests should feed known packets for all four product formats, checksum failures, invalid slot numbers, contact release transitions, and disconnect while serial traffic is active.

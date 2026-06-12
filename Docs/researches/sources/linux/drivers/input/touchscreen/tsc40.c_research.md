# Research: sources/linux/drivers/input/touchscreen/tsc40.c

## Purpose
This file implements a serial input driver for TSC-10/25/40 compatible touchscreens. It parses five-byte RS232 packets from the serio layer and reports single-touch X/Y coordinates plus `BTN_TOUCH`.

## Important APIs/Data Structures
- `struct tsc_ser` stores the input device, serio port, packet index, five-byte packet buffer, and physical path.
- `tsc_interrupt()` is the byte-wise serio interrupt parser and packet synchronizer.
- `tsc_process_data()` extracts 10-bit X/Y coordinates and reports input events.
- `tsc_connect()` and `tsc_disconnect()` manage serio and input-device lifecycle.

## Control Flow
When a `SERIO_TSC40` port appears, connect allocates state and an input device, opens the serio port, and registers the input device. Each received byte advances a packet index. The first byte is validated as a sync/status byte, bytes 1 and 3 are checked for high-bit cleanliness, byte 4 completes a coordinate packet, and pen-up status in byte 0 reports release immediately.

## Dependencies
The driver depends on the serio subsystem, RS232 protocol IDs, Linux input core, and normal kernel allocation helpers. It does not use firmware properties or platform data.

## Integration Points
It binds through the serio id table with `.proto = SERIO_TSC40` and registers an input device named `TSC-10/25/40 Serial TouchScreen`. Coordinates are reported as `ABS_X` and `ABS_Y` in the 0 to 0x3ff range.

## Risks
Packet synchronization is simple and resets on unexpected bytes, so line noise may cause dropped packets. The protocol reports only touch state and coordinates; there is no pressure, multitouch, or calibration support.

## Test/Build Signals
Build with the TSC40 serio touchscreen option. Runtime signals are successful serio binding, clean packet parsing with no repeated unsynchronized debug messages, and input events showing press, movement, and release.

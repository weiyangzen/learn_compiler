# Research: sources/linux/drivers/input/touchscreen/hampshire.c

## Purpose
`hampshire.c` is a serio RS232 driver for Hampshire 4-byte serial touchscreens. It reconstructs packed X/Y coordinates and touch state from the serial byte stream.

## Important APIs/Data Structures
`struct hampshire` holds the input device, serio port, packet index, 4-byte data buffer, and physical path. Macros define packet length, begin-byte bit, touch bit, coordinate bounds, and bit extraction formulas. Main functions are `hampshire_interrupt()`, `hampshire_process_data()`, `hampshire_connect()`, and `hampshire_disconnect()`.

## Control Flow
The interrupt stores each byte at the current index. If the first byte has the begin-byte bit, `hampshire_process_data()` advances the index and, after four bytes, reports X, Y, touch state, syncs input, and resets the index. If synchronization is lost, it logs the unexpected first byte and waits for a valid begin byte. Connect creates and registers a BUS_RS232 input device with ABS ranges of `0..0x1000`.

## Dependencies
It depends on serio and input core only, plus normal allocation/module helpers.

## Integration Points
The serio ID table matches `SERIO_HAMPSHIRE` on RS232. The driver is intended for serial-device registration through the serio subsystem and exposes an input device named `Hampshire Serial TouchScreen`.

## Risks
Synchronization relies entirely on the top bit of the first byte and a fixed 4-byte packet. If bytes are dropped, intermediate data is discarded until a valid start byte appears. The driver reports raw device coordinates without touchscreen property overrides.

## Test/Build Signals
`module_serio_driver()` and the serio device table provide build/autoload signals. Useful runtime signals are connect/open success and debug logs for unsynchronized bytes.

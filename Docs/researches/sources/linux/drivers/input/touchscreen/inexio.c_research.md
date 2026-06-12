# Research: sources/linux/drivers/input/touchscreen/inexio.c

## Purpose
`inexio.c` is a serio RS232 driver for iNexio serial touchscreens. It parses 5-byte packets inside a larger receive buffer and reports single-touch absolute coordinates.

## Important APIs/Data Structures
`struct inexio` stores input device, serio port, current packet index, up to 16 bytes of data, and physical path. Macros define packet start bit, touch bit, coordinate limits, and X/Y extraction. Main functions are `inexio_interrupt()`, `inexio_process_data()`, `inexio_connect()`, and `inexio_disconnect()`.

## Control Flow
The interrupt writes each byte to the current buffer index. If the first byte has the response-begin bit, `inexio_process_data()` advances the index and, after five bytes, reports X, Y, touch state, syncs, and resets the index. If the first byte is not synchronized, a debug message is printed and the packet is not advanced. Connect allocates state/input, sets BUS_RS232 IDs and ABS ranges, opens serio, and registers input.

## Dependencies
The driver depends on serio, input core, slab allocation, and module infrastructure.

## Integration Points
The serio table matches `SERIO_INEXIO` over RS232. The input device is named `iNexio Serial TouchScreen`, with raw coordinate range `0..0x3fff`.

## Risks
Synchronization is simple and can repeatedly log on noisy streams. The code does not use touchscreen property parsing or calibration. Packet bounds are fixed, and only the first five bytes carry reported data.

## Test/Build Signals
`module_serio_driver()` and `MODULE_DEVICE_TABLE(serio, ...)` are build/autoload signals. Runtime signals are serio open/input registration success and debug output for unsynchronized bytes.

# Research: sources/linux/drivers/input/touchscreen/touchright.c

## Purpose
`touchright.c` implements a serio/RS232 driver for Touchright serial touchscreens. It parses five-byte packets into 9-bit X/Y coordinates and reports BTN_TOUCH.

## Important APIs/Data Structures
`struct tr` stores the input device, serio port, current packet index, five-byte packet buffer, and physical path. Packet constants define status byte `0x40` with bit 0 as touch state, five-byte packet length, and coordinate ranges 0..0x1ff. The driver uses the serio device ID table and input absolute/key reporting.

## Control Flow
Connect allocates state/input, configures input identity as `BUS_RS232` and vendor `SERIO_TOUCHRIGHT`, sets EV_KEY/EV_ABS and ABS_X/Y ranges, stores serio driver data, opens the port, and registers input. The interrupt callback stores each byte, checks the first byte status pattern, increments the packet index, and after five bytes reports X as `(byte1 << 5) | (byte2 >> 1)`, Y as `(byte3 << 5) | (byte4 >> 1)`, touch state, and syncs. Disconnect unregisters input, closes serio, clears driver data, and frees memory.

## Dependencies
The driver depends on serio RS232 protocol matching, input core, and memory allocation. It has no platform firmware or power-management dependencies.

## Integration Points
It registers a serio driver named `touchright` for `SERIO_TOUCHRIGHT`. The input device name is `Touchright Serial TouchScreen`, and userspace receives legacy single-touch ABS_X/ABS_Y plus BTN_TOUCH events.

## Risks
If the first byte is invalid, the code neither resets `idx` explicitly nor consumes alternate synchronization bytes beyond the simple pattern check; persistent noise could stall or misalign parsing. Payload bytes are not validated. There is no checksum, pressure, or calibration handling. Coordinates are raw and require userspace calibration for screen mapping.

## Test/Build Signals
Build with serio Touchright support. Runtime tests should simulate valid frames, invalid leading bytes, releases, coordinate extremes, serio open/register failure paths, and disconnect cleanup.

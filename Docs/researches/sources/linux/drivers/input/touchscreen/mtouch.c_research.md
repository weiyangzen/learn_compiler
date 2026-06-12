# Research: sources/linux/drivers/input/touchscreen/mtouch.c

## Purpose

This file implements a serio driver for 3M/MicroTouch serial touchscreens using the Format Tablet protocol. It parses serial bytes into single-touch X/Y and `BTN_TOUCH` input events.

## Important APIs/Data Structures

- `struct mtouch` stores the input device, serio port, current byte index, packet buffer, and physical path.
- `mtouch_interrupt()` receives one serial byte at a time and routes packets by their first byte.
- `mtouch_process_format_tablet()` decodes 5-byte touch packets.
- `mtouch_process_response()` consumes controller response frames bounded by begin/end bytes but does not interpret them.
- `mtouch_connect()` and `mtouch_disconnect()` manage serio open/close and input registration.

## Control Flow

The serio core calls connect for RS232 devices with protocol `SERIO_MICROTOUCH`. Connect allocates state and input, sets 14-bit X/Y ranges, attaches state to the serio port, opens the port, and registers input. Each interrupt byte is appended at `idx`. If the first byte has the status bit, a 5-byte packet reports X, inverted Y, touch state, and syncs input. If the first byte is a response begin byte, the response parser advances until the end byte or maximum length. Disconnect unregisters input, closes serio, clears driver data, and frees state.

## Dependencies

The driver depends on the serio subsystem, RS232 protocol IDs, input core, and kernel allocation/logging facilities.

## Integration Points

It binds through `SERIO_RS232` / `SERIO_MICROTOUCH`. Userspace sees an input device named `MicroTouch Serial TouchScreen` with bus type `BUS_RS232`.

## Risks

The parser has minimal resynchronization: unknown first bytes produce debug output but do not explicitly reset `idx`. Response packets are not interpreted. Y is inverted against `MTOUCH_MAX_YC`, which is protocol/device-specific. Serial framing errors are not handled beyond the byte stream supplied by serio.

## Test/Build Signals

Build requires serio and input support. Runtime tests should feed valid 5-byte touch packets, release packets, response frames up to 16 bytes, and malformed leading bytes to verify synchronization and input reporting.

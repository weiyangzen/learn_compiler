# Research: sources/linux/drivers/input/touchscreen/egalax_ts_serial.c

## Purpose

This file implements a serio/RS-232 driver for EETI eGalax serial touchscreens. It assembles 5- or 6-byte packets, decodes resolution-dependent X/Y coordinates, and reports single-touch input events.

## Important APIs/Data Structures

- `struct egalax` stores input, serio port, packet index, packet buffer, and physical path.
- `egalax_interrupt()` collects bytes, validates the start bit, determines packet length from the pressure bit, and processes complete packets.
- `egalax_process_data()` extracts coordinate resolution, X/Y values, and touch state.
- `egalax_connect()` and `egalax_disconnect()` manage serio and input lifetimes.

## Control Flow

Connect allocates state/input, initializes RS-232 input metadata and coordinate ranges, stores drvdata, opens the serio port, and registers input. The interrupt handler appends each byte. If the first byte lacks the start bit, it logs unsynchronized data and resets. Otherwise it waits for five bytes, or six when the pressure bit is set, then decodes coordinates from 7-bit chunks shifted according to resolution bits, reports BTN_TOUCH and ABS_X/ABS_Y, syncs input, and resets the packet index. Disconnect closes serio, clears drvdata, unregisters input, and frees state.

## Dependencies

- Serio subsystem with protocol `SERIO_EGALAX`.
- Linux input core.
- RS-232 attachment through platform setup or inputattach.

## Integration Points

- The serio ID table binds RS-232 eGalax devices.
- Pressure-bit packets are accepted for length but pressure itself is not reported.
- Coordinate range is fixed at 0 to `0x4000`.

## Risks

- A packet with pressure data ignores the pressure byte, so userspace sees only position and touch state.
- Resynchronization resets only when the first byte is invalid; corrupted payload bytes can cause a malformed report.
- The driver assumes the legacy serial protocol and has no runtime device query.

## Test/Build Signals

- Build signal: `module_serio_driver(egalax_drv)` registers the serial driver.
- Runtime signal: start-bit packets should report BTN_TOUCH plus ABS_X/ABS_Y.
- Disconnect signal: serio close and input unregister should free the non-devm allocations cleanly.

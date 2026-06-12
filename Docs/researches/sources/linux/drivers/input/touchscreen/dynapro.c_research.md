# Research: sources/linux/drivers/input/touchscreen/dynapro.c

## Purpose

This file implements a serio/RS-232 input driver for Dynapro serial touchscreens. It decodes fixed three-byte packets from the serio stream and reports single-touch X/Y plus BTN_TOUCH.

## Important APIs/Data Structures

- `struct dynapro` stores the input device, serio port, packet index, three-byte packet buffer, and physical path.
- `dynapro_interrupt()` receives each serial byte, checks synchronization on the first byte, and feeds packet assembly.
- `dynapro_process_data()` decodes X, Y, and touch state once three bytes are collected.
- `dynapro_connect()` allocates state/input, opens the serio port, and registers the input device.
- `dynapro_disconnect()` unregisters input, closes serio, and frees state.

## Control Flow

When a matching serio RS-232 device is attached, connect allocates state, initializes input metadata and ABS_X/ABS_Y ranges, stores drvdata, opens the serio port, and registers input. Each incoming byte is placed at the current packet index. If the first byte has the begin bit, packet processing advances; otherwise the byte is logged as unsynchronized. After three bytes, the driver decodes 10-bit X and Y from packed bits, reports BTN_TOUCH according to the touch bit, syncs input, and resets the index. Disconnect reverses the registration and serio-open sequence.

## Dependencies

- Linux serio subsystem and `SERIO_DYNAPRO` protocol IDs.
- Linux input core.
- Userspace or platform serio attachment, typically via inputattach.

## Integration Points

- The serio ID table binds RS-232 ports with protocol `SERIO_DYNAPRO`.
- Input consumers receive a device named `Dynapro Serial TouchScreen`.
- Coordinate range is fixed at 0 to `0x3ff` for both axes.

## Risks

- Resynchronization checks only the first byte's begin bit; mid-packet corruption can produce one bad report before recovery.
- There is no pressure or multitouch support.
- The driver assumes exactly the legacy three-byte Dynapro format.

## Test/Build Signals

- Build signal: `module_serio_driver(dynapro_drv)` registers the serio driver.
- Runtime signal: three-byte packets beginning with `0x80` set should emit ABS_X/ABS_Y and BTN_TOUCH.
- Disconnect signal: input unregister and serio close should release resources without devm helpers.

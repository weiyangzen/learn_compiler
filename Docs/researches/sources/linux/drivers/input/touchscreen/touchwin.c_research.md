# Research: sources/linux/drivers/input/touchscreen/touchwin.c

## Purpose
`touchwin.c` implements a serio/RS232 driver for Touchwindow serial touchscreens. The hardware continuously emits zeros when idle and emits a three-byte X/Y/Y packet when touched.

## Important APIs/Data Structures
`struct tw` stores the input device, serio port, packet index, current touched state, three-byte packet buffer, and physical path. The driver defines 8-bit coordinate ranges 0..0xff and uses serio connect/disconnect/interrupt callbacks plus input key/absolute reporting.

## Control Flow
Connect allocates state/input, sets identity to `BUS_RS232` and `SERIO_TOUCHWIN`, configures EV_KEY/EV_ABS, sets ABS_X/Y ranges, opens the serio port, and registers input. The interrupt callback treats nonzero bytes as touch packet data. When three bytes are collected and the two Y bytes match, it reports X, Y, BTN_TOUCH=1, syncs, and resets the packet index. A zero byte after a touched state reports BTN_TOUCH=0, syncs, clears packet index, and marks the device untouched. Disconnect unregisters input, closes serio, clears driver data, and frees memory.

## Dependencies
The driver depends on serio RS232 protocol matching and input core. It has no bus power management, firmware, GPIO, or platform data.

## Integration Points
It registers a serio driver named `touchwin` for `SERIO_TOUCHWIN`. Userspace sees `Touchwindow Serial TouchScreen` with single-touch ABS_X/ABS_Y and BTN_TOUCH.

## Risks
The packet parser uses zero as release and nonzero as data, so a legitimate coordinate byte of zero cannot appear inside a touch packet without being treated as release. Packet validation only checks duplicate Y bytes. If three nonzero bytes fail the Y/Y check, `idx` is not reset immediately, so further noise can run past the intended packet boundary unless external behavior reintroduces zeros. Coordinate data is raw and low resolution.

## Test/Build Signals
Build with serio Touchwin support. Runtime tests should cover idle zero streams, valid three-byte touch reports, release after touch, mismatched duplicate-Y frames, coordinate values near limits, and connect/disconnect failure cleanup.

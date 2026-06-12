# Research: sources/linux/drivers/input/touchscreen/fujitsu_ts.c

## Purpose

This file implements a serio/RS-232 driver for Fujitsu serial touchscreens. It decodes five-byte packets, reports single-touch X/Y coordinates, and derives BTN_TOUCH state from the packet's button bits.

## Important APIs/Data Structures

- `struct fujitsu` stores the input device, serio port, packet index, five-byte buffer, and physical path.
- `fujitsu_interrupt()` performs packet synchronization, byte collection, coordinate decoding, and event reporting.
- `fujitsu_connect()` allocates state/input, opens the serio port, and registers the input device.
- `fujitsu_disconnect()` unregisters input, closes serio, clears drvdata, and frees state.

## Control Flow

Connect allocates driver state and input, initializes RS-232 metadata with vendor `SERIO_FUJITSU`, sets BTN_TOUCH and 0-4096 X/Y ranges, stores serio drvdata, opens the serio port, and registers input. The interrupt handler waits for a first byte whose upper nibble is `0x8`; subsequent bytes must not have bit 7 set or the parser resets. After five bytes, it decodes X from bytes 2/1 and Y from bytes 4/3, reports touch as true unless the low two bits equal 2, syncs input, and resets the index. Disconnect safely unregisters and releases the input device around serio close.

## Dependencies

- Serio subsystem with protocol `SERIO_FUJITSU`.
- Linux input core.
- RS-232 attachment through platform setup or inputattach.

## Integration Points

- The serio ID table binds Fujitsu protocol devices.
- Input consumers receive a device named `Fujitsu Serial Touchscreen`.
- Packet comments document calibration and correction bits in the first byte, though only touch state is used.

## Risks

- Corrupt payload bytes with bit 7 set cause resync and drop the partial packet.
- The coordinate maximum is fixed at 4096 without runtime calibration.
- No pressure, multitouch, or device-query support is implemented.

## Test/Build Signals

- Build signal: `module_serio_driver(fujitsu_drv)` registers the driver.
- Runtime signal: valid five-byte packets should emit ABS_X/ABS_Y and BTN_TOUCH.
- Resync signal: invalid start or payload bytes should be ignored without reporting stale coordinates.

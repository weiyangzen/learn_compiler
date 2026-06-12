# Research: sources/linux/drivers/input/joystick/warrior.c

## Purpose
This file implements the Logitech WingMan Warrior RS-232 joystick driver. It decodes variable-length packets into buttons, absolute axes, hat axes, throttle, and a relative spinner.

## Important APIs and Data Structures
- `warrior_lengths` maps packet type nibbles to expected packet lengths.
- `struct warrior` stores input device, packet index, expected length, packet buffer, and physical path.
- `warrior_process_packet()` handles button packets, XY-axis packets, and throttle/spinner/hat packets.
- `warrior_interrupt()` detects packet starts by bit 7, selects packet length, buffers data, and processes packets on completion.

## Control Flow
On serio connect, the driver allocates state, configures `EV_KEY`, `EV_REL`, and `EV_ABS` capabilities, opens the serio port, and registers the input device. Incoming bytes with bit 7 set start a new packet and determine expected length from `warrior_lengths`. Completed packets are decoded according to packet type and synchronized. Disconnect closes serio, unregisters input, and frees state.

## Dependencies
The file depends on serio, input, module, slab, and kernel APIs. It binds `SERIO_WARRIOR` over `SERIO_RS232` and identifies the input device as `BUS_RS232`.

## Integration Points
It registers through `module_serio_driver(warrior_drv)`. The input device exposes four buttons, `REL_DIAL`, `ABS_X`, `ABS_Y`, `ABS_THROTTLE`, `ABS_HAT0X`, and `ABS_HAT0Y`.

## Risks
Variable-length framing relies on the high bit and `warrior_lengths`; unknown type lengths of zero can drop data. Axis and relative spinner extraction use sign bits packed into the packet type byte, so field changes are easy to break. There is no checksum. The driver emits `input_sync()` after every processed packet, so partial state updates may be visible across multiple packet types.

## Test and Build Signals
Build requires serio and input support. Runtime testing should inject packet types 1, 3, and 5, validate spinner relative motion, confirm hat direction signs, and test recovery after an unexpected start byte.

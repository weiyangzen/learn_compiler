# Research: sources/linux/drivers/input/joystick/iforce/iforce-serio.c

## Purpose
This file implements the RS232/serio transport for I-Force joysticks and wheels. It frames outgoing packets for serial transmission, parses incoming serial bytes, handles synchronous ID queries, and connects the transport to the shared I-Force core.

## Important APIs/data structures
`struct iforce_serio` embeds `struct iforce` and stores the serio pointer, receive parser indices, checksum state, expected response ID, command response buffer, and incoming data buffer. `iforce_serio_xport_ops` supplies `xmit`, `get_id`, `start_io`, and `stop_io` to the common core.

## Control flow
`iforce_serio_connect()` allocates transport state, sets `xport_ops`, opens serio, and calls `iforce_init_device()`. Outgoing packets are emitted by `iforce_serio_xmit()` with start byte `0x2b` and checksum. Incoming bytes in `iforce_serio_irq()` advance through start, ID, length, payload, and completion states; matching query responses wake waiters, otherwise data packets are passed to `iforce_process_packet()`.

## Dependencies
The file depends on the serio bus, `SERIO_IFORCE` protocol, shared iforce exported functions, waitqueue signaling, and serial write wakeups.

## Integration points
It registers a `serio_driver` named `iforce` and creates `BUS_RS232` input devices via the common initializer. Users usually reach this path through inputattach or a serio provider for the COM port.

## Risks
The receive parser tracks checksum accumulation but does not visibly validate the final checksum byte. `iforce_serio_stop_io()` is a TODO and does not wait for final packets. Parser resync is simple and may drop partial packets on unexpected IDs or lengths.

## Test/build signals
Build under `CONFIG_JOYSTICK_IFORCE_232` with serio support. Runtime tests should cover ID query timeouts, byte-by-byte frame parsing, write wakeup continuing queued sends, disconnect cleanup, and behavior on malformed length/checksum data.

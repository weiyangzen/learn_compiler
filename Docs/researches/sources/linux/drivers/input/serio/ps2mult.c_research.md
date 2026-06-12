# Research: sources/linux/drivers/input/serio/ps2mult.c

## Purpose
`ps2mult.c` implements the TQC PS/2 multiplexer serio driver. It binds to an underlying RS232 `SERIO_PS2MULT` port and creates separate keyboard and mouse `SERIO_8042` child ports.

## Important APIs/data structures
`struct ps2mult` stores the upstream serio, two `ps2mult_port` children, a lock, current input/output port selectors, and escape state. Control bytes include keyboard selector, mouse selector, escape, byte sync, session start, and session end. The serio ID table matches `SERIO_RS232` with `SERIO_PS2MULT`.

## Control flow
Connect verifies upstream write support, allocates state, creates two child serio ports, opens the upstream port, resets the multiplexer session, selects the keyboard, and registers children. Child writes switch output selector as needed, escape control bytes, and write upstream. Upstream interrupts parse escapes and control bytes, update input port selection, and forward ordinary data to the registered child port. Reconnect resets the session; disconnect ends it and closes upstream.

## Dependencies
The driver depends on the serio bus driver model, locking, memory allocation, and upstream hardware/firmware that speaks the TQC multiplexer byte protocol.

## Integration points
It is both a serio driver on the parent and a serio port provider for children. Upper PS/2 keyboard/mouse drivers bind to the child ports, while lower serial hardware supplies parent bytes.

## Risks
Selector/control bytes must be escaped correctly or data can be misrouted. Input routing follows explicit selectors or BSYNC matching output port. Child `registered` flags protect against delivery after stop, but parent input still parses.

## Test/build signals
Build with serio support. Runtime success includes binding to a `SERIO_PS2MULT` parent, session reset bytes sent, two child ports registered, and keyboard/mouse bytes demultiplexed without escape-state corruption.

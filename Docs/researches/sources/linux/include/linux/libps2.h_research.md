# Research: sources/linux/include/linux/libps2.h

## Purpose
`libps2.h` declares shared PS/2 protocol helpers used by keyboard, mouse, and other serio-based PS/2 device drivers.

## Important APIs/Data Structures
`enum ps2_disposition` tells the interrupt path whether to process, ignore, or treat a byte as an error. `ps2_pre_receive_handler_t` and `ps2_receive_handler_t` are protocol hooks. `struct ps2dev` stores the serio port, command mutex, waitqueue, command flags, command response buffer/count, NAK byte, and receive handlers. APIs initialize the object, send bytes, drain pending bytes, bracket commands, execute commands, issue sliced commands, identify keyboard IDs, and handle serio interrupts.

## Control Flow
Drivers call `ps2_init()` with protocol-specific handlers. Commands are serialized with `cmd_mutex`, send bytes to the serio port, then wait on `wait` for interrupt-received response bytes to fill `cmdbuf`. `ps2_interrupt()` receives raw bytes, lets the pre-handler classify them, and either processes command responses or forwards bytes to the protocol receive handler.

## Dependencies
It depends on bit operations, interrupts, mutexes, kernel types, waitqueues, and serio declarations supplied by implementation context.

## Integration Points
AT keyboard, PS/2 mouse, and related serio drivers use this library to avoid duplicating command/ACK/NAK handling. The serio core invokes `ps2_interrupt()` from receive interrupt context.

## Risks
Command/interrupt races are central: response bytes must wake the right waiter and not be consumed as normal data. Timeouts and NAK handling must leave the device in a recoverable state. Receive handlers execute in interrupt context and must obey context constraints.

## Test/Build Signals
Build with serio, atkbd, and psmouse users. Runtime signals include keyboard/mouse probing, command ACK/NAK handling, timeout recovery, sliced command behavior, interrupt byte routing, and hot-unplug during command execution.

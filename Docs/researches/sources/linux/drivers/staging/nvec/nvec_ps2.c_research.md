# Research: sources/linux/drivers/staging/nvec/nvec_ps2.c

## Purpose
Implements the NVEC PS/2 mouse bridge by exposing EC mouse data as a Linux serio port.

## Important APIs/Data Structures
`struct nvec_ps2` stores the serio port, notifier block, and parent `nvec_chip`. Subcommands cover sending PS/2 commands, receiving bytes, enabling fixed-size auto receive, and canceling auto receive. `PACKET_SIZE` is six bytes.

## Control Flow
Probe allocates a serio port of type `SERIO_8042`, assigns write/start/stop callbacks, registers an NVEC notifier, and registers the serio port. Starting streaming sends `AUTO_RECEIVE_N`; stopping sends `CANCEL_AUTO_RECEIVE`. Serio writes issue a synchronous NVEC PS/2 command and replay the response through the notifier path. The notifier forwards `NVEC_PS2_EVT` and command response payload bytes to `serio_interrupt()`. Suspend disables mouse streaming; resume restarts it and sends enable.

## Dependencies
Depends on NVEC parent APIs, serio core, platform child devices, and PS/2 command conventions.

## Integration Points
Instantiated by the `nvec-mouse` MFD cell. The kernel psmouse stack binds to the registered serio port.

## Risks
Uses one static `ps2_dev`, so multiple instances are unsupported. Command responses assume a specific EC layout. Remove calls EC commands before unregistering the serio port, so failures are not surfaced to callers. Streaming packet size is fixed at six bytes.

## Test/Build Signals
Probe should register a serio port named `nvec mouse`; psmouse should receive motion/button bytes, suspend should stop traffic, and resume should restore mouse operation.

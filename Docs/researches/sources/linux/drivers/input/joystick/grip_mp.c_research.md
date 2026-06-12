# Research: sources/linux/drivers/input/joystick/grip_mp.c

## Purpose
This gameport driver targets the Gravis Grip Multiport, a hub for up to four 9-pin digital gamepads/joysticks. It initializes the hub into digital mode, decodes 28-bit packets, dynamically registers per-slot input devices, and reports slot state changes.

## Important APIs/data structures
`struct grip_mp` stores the gameport, per-slot `struct grip_port *` pointers, and read counters. `struct grip_port` holds the input device, mode, registered state, cached button/axis values, and dirty flag. Packet status flags such as `IO_GOT_PACKET`, `IO_RETRY`, and `IO_RESET` drive the multi-stage protocol state machine.

## Control flow
`grip_connect()` opens the gameport raw, sets a poll handler, runs `multiport_init()`, and verifies at least one slot is active. Initialization sends a magic sequence with `dig_mode_start()`, repeatedly decodes packets until slot state is valid, and registers slots on first real gamepad packet through `register_slot()`. Polling reads up to four packets, handles retries, updates dirty slot state, and reports changed slots.

## Dependencies
The code depends on gameport raw mode, IRQ-disabled multiport I/O, input core, delay helpers, and dynamic input registration from the polling path.

## Integration points
It registers a `gameport_driver` named `grip_mp`. Slots become `BUS_GAMEPORT` Gravis input devices only after packets identify a supported Grip pad. Input open/close starts/stops polling for the shared hub.

## Risks
`struct grip_mp` contains pointers to `struct grip_port`, but the visible code allocates only `struct grip_mp` and then dereferences `grip->port[slot]`; without allocation elsewhere this is a null-pointer risk. Dynamic unregister/register during packet processing needs careful lifetime handling with open devices. Timing and parity validation are strict and may fail on marginal adapters.

## Test/build signals
Build with gameport/input support. Runtime validation should specifically exercise probe initialization to catch the per-slot allocation issue, then verify slot add/remove packets, dirty-state reporting, read/bad counters, and clean disconnect unregistering all registered slot devices.

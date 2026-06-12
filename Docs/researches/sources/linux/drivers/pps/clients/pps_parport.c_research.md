# Research: sources/linux/drivers/pps/clients/pps_parport.c

## Purpose
This client exposes a parallel port interrupt pin as a PPS source. It captures assert events from the parport IRQ and can poll for the clear edge within a bounded loop.

## Important APIs/Data Structures
The private state is `struct pps_client_pp` with parport device, PPS device, clear-wait counters, and an index allocated from `pps_client_index`. Key functions are `parport_attach()`, `parport_detach()`, `parport_irq()`, and `signal_is_set()`. Module parameter `clear_wait` controls clear-edge polling.

## Control Flow
Parport attach validates `clear_wait`, allocates state and an index, registers an exclusive parport device with IRQ callback, claims the port, registers a PPS source, enables parport IRQs, and records state. The IRQ handler timestamps the assert edge first, optionally disables local IRQs while polling the ACK status bit for a clear edge, emits assert alone or assert plus clear, and disables clear capture after repeated timeouts. Detach disables IRQs, unregisters PPS, releases/unregisters parport state, frees the ID, and frees memory.

## Dependencies
The file depends on parport APIs, PPS core APIs, local IRQ control, IDA allocation, and module parameter handling.

## Integration Points
It registers a `parport_driver` via `module_parport_driver()` and emits LinuxPPS events through `pps_event()`.

## Risks
Clear-edge capture performs bounded busy polling with local IRQs disabled, so `clear_wait` must remain low. `parport_detach()` relies on `port->cad` and name comparison, noted as ugly in the source. Echo support is marked TODO.

## Test/Build Signals
Build requires `CONFIG_PPS_CLIENT_PARPORT` and `PARPORT`. Runtime success includes `attached to <port>` logging and PPS assert/clear sequence increments under parport IRQ activity.

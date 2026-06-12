# Research: sources/linux/drivers/pcmcia/socket_sysfs.c

## Purpose
Provides common sysfs attributes for PCMCIA sockets, exposing card type, voltages, power-management state, IRQ mask, resource setup state, and manual insert/eject/requery triggers.

## Important APIs/data structures
Exports `pccard_sysfs_add_socket()` and `pccard_sysfs_remove_socket()`. Attribute handlers operate on `struct pcmcia_socket` via `to_socket()`, inspect `s->state` and `s->socket`, and send events with `pcmcia_parse_uevents()`.

## Control flow
Socket registration code calls add-socket to create an attribute group. Read handlers format current state or return `-ENODEV` when no card is present. Write handlers validate nonempty input, update state such as `irq_mask` or `resource_setup_done` under `ops_mutex` when needed, and trigger PCMCIA user events for insert, suspend, resume, eject, or requery.

## Dependencies
Depends on Linux device/sysfs APIs, mutexes, string helpers, PCMCIA socket-service headers, and internal Card Services declarations.

## Integration points
This file is part of the PCMCIA core support used by all socket drivers. Resource-manager sysfs in `rsrc_nonstatic.c` complements these common socket attributes for dynamic-resource sockets.

## Risks
Manual sysfs writes can force core state transitions independent of physical card changes. `card_irq_mask` applies a bitwise AND with the provided mask, so it can only restrict currently allowed IRQs rather than replace the mask.

## Test/build signals
Successful socket registration should produce the attribute group. Runtime validation includes correct values for card voltage/type when present and expected PCMCIA event handling after writing control attributes.

# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_transport.h

## Purpose
This header declares transport helpers shared by QP group creation and debug visibility.

## Important APIs/Data Structures
It declares string conversion, socket formatting, custom port reservation/unreservation, socket fd get/put, socket address extraction, and subsystem init/fini functions. It uses `enum usnic_transport_type` from `usnic_abi.h`.

## Control Flow
The header itself has no executable flow. Comments document ownership requirements: callers must release sockets with `usnic_transport_put_socket`, and port reservation can either request a specific port or ask the driver to choose one.

## Dependencies
It includes `usnic_abi.h` for transport enum and spec definitions. Function prototypes use `struct socket`, integer address/port types, and kernel networking conventions.

## Integration Points
`usnic_ib_main.c` calls init/fini. `usnic_ib_qp_grp.c` calls reservation and socket helpers during flow lifecycle. `usnic_debugfs.c` calls string/socket format helpers.

## Risks
The ownership contract is not enforced by types; mismatched reserve/unreserve or get/put causes leaked ports or socket references. IPv4-only behavior is part of the implementation and should be reflected by callers.

## Test/Build Signals
Build signals are matching prototypes with `usnic_transport.c`. Runtime signals are transport names in debugfs and correct flow creation/cleanup for both supported transport types.

# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_fwd.h

## Purpose
This header defines the forwarding abstraction used by usNIC QP groups to manipulate PF firmware filters and VF queue state.

## Important APIs/Data Structures
`struct usnic_fwd_dev` stores PF PCI/netdev identity plus cached link, MAC, MTU, IPv4 address, and lock. `struct usnic_fwd_flow` records firmware flow ID, forwarding device, and VF index. `struct usnic_filter_action` wraps a VF index and enic action. Inline helpers initialize custom usNIC and IPv4 UDP filters.

## Control Flow
The inline filter helpers set enic filter type, required field masks, protocol values, destination address/port, and usNIC protocol fields. The declared functions are implemented in `usnic_fwd.c`.

## Dependencies
It depends on kernel if/netdevice/PCI/IPv4 headers, `usnic_abi.h`, common packet constants, and enic `vnic_devcmd.h` filter/action definitions.

## Integration Points
QP group code uses the inline helpers before calling `usnic_fwd_alloc_flow`. Main device code updates `usnic_fwd_dev` state in response to netdev and inet events.

## Risks
The inline helpers must match firmware filter semantics. For UDP filters, address and port are optional at initialization but later validation requires both for IPv4 5-tuple filters. Incorrect protocol-version constants would silently steer no packets.

## Test/Build Signals
Successful compilation verifies enic filter definitions are visible. Runtime tests should confirm both custom RoCE and UDP transports create filters that steer packets to the expected RQ index.

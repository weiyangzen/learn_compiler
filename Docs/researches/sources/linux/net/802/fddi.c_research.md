# Research: sources/linux/net/802/fddi.c

## Purpose
This file provides generic FDDI netdevice setup, transmit header construction, and receive protocol classification.

## Important APIs/data structures
- `fddi_header()` builds outgoing FDDI MAC plus LLC/SNAP headers.
- `fddi_type_trans()` classifies received frames, adjusts skb data, and sets packet type.
- `fddi_header_ops` installs header creation for FDDI devices.
- `alloc_fddidev()` allocates and initializes an `fddi%d` netdevice.

## Control flow
Drivers allocate devices via `alloc_fddidev()`, which applies `fddi_setup()`. Transmit header construction selects SNAP framing for IPv4, IPv6, and ARP, otherwise a shorter 802.2 form, then fills source and optional destination addresses. Receive classification treats DSAP `0xe0` as 802.2, otherwise pulls the SNAP header and returns its EtherType. It marks multicast, broadcast, or other-host packets based on destination address and promiscuous mode.

## Dependencies
The file depends on FDDI header definitions, netdevice APIs, skb helpers, Ethernet protocol constants, and module/export support.

## Integration points
FDDI drivers call `alloc_fddidev()` and call `fddi_type_trans()` for receive path protocol setup before passing skbs upward. Generic networking consumes `header_ops`.

## Risks
Receive parsing assumes enough linear data for FDDI headers; callers must supply valid skbs. The type translation has simplified SNAP assumptions. Header length and MTU constants must match FDDI device expectations or upper-layer MTU calculations will be wrong.

## Test/build signals
Build requires `CONFIG_FDDI`. Runtime tests should cover IPv4/IPv6/ARP SNAP transmit headers, non-SNAP protocol headers, receive type translation, multicast/broadcast detection, and exported symbol availability to drivers.

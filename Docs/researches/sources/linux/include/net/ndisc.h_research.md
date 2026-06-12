# Research: sources/linux/include/net/ndisc.h

## Purpose
This header defines IPv6 Neighbor Discovery data structures, option parsing helpers, per-device operation hooks, neighbour lookup helpers, and ND/MLD init and packet APIs.

## Important APIs and Data Structures
Key types include `struct ndisc_options` for parsed ND options and `struct ndisc_ops` for device-specific option formatting/parsing, address updates, and redirect handling. Helpers compute option space/padding, access link-layer address option data, hash and look up IPv6 neighbours, confirm gateways, and wrap `ndisc_ops` methods. APIs initialize/cleanup ND and IGMPv6/MLD, receive ND packets, create/send NS/NA/RS/redirect messages, map multicast addresses, update neighbours, and notify/sysctl IPv6 interface changes.

## Control Flow
Receive flow parses ICMPv6 ND options into `ndisc_options`, validates device-specific address options, and updates neighbour cache state. Transmit flow computes option space, fills link-layer address options through generic or device-specific ops, and sends ICMPv6 ND messages. Lookup helpers use the neighbour table for IPv6 addresses and device context.

## Dependencies
It depends on IPv6 address/device types, ICMPv6, neighbour cache APIs, sk_buffs, netdevices, sysctl, RCU, and optional device-specific ND operations such as 802.15.4 address handling.

## Integration Points
It integrates IPv6 address configuration, neighbour cache management, router discovery, redirect handling, multicast listener code, and device-specific link-layer addressing.

## Risks
ND option length/padding, device address lengths, RCU neighbour lookup, and skb length validation are high-risk areas. Incorrect option parsing can corrupt neighbour state or accept malformed router advertisements.

## Test and Build Signals
Build signals are IPv6 and neighbour-cache builds. Runtime signals include successful NS/NA/RS/redirect exchange, parsed prefix/MTU/link-layer options, multicast mapping, and neighbour cache updates with correct drop reasons for invalid packets.

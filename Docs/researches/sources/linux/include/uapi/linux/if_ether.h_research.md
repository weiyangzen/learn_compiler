# Research: sources/linux/include/uapi/linux/if_ether.h

## Purpose
This header defines Ethernet link-layer constants and the UAPI Ethernet header layout. It includes address/header/frame sizes, MTU bounds, EtherType values, internal packet protocol IDs, and `struct ethhdr`.

## Important APIs and Data Structures
Constants such as `ETH_ALEN`, `ETH_HLEN`, `ETH_DATA_LEN`, `ETH_FRAME_LEN`, `ETH_MIN_MTU`, and `ETH_MAX_MTU` define frame sizing. `ETH_P_*` values identify Ethernet protocols and Linux internal packet types. `struct ethhdr` contains destination/source MAC addresses and protocol field.

## Control Flow
Packet parsing reads `struct ethhdr`, checks the protocol/EtherType field, and dispatches payload decoding to IPv4, IPv6, ARP, VLAN, MPLS, or another registered protocol. Socket users can bind packet sockets to `ETH_P_*` values.

## Dependencies
It includes `<linux/types.h>` and uses libc-compat gating for `struct ethhdr` exposure.

## Integration Points
This is a foundational networking UAPI used by packet sockets, network drivers, protocol stacks, bridges, VLAN code, and packet capture tools.

## Risks
Some `ETH_P_*` values are internal pseudo-protocols rather than on-wire EtherTypes. Consumers must handle network byte order for `h_proto` and must not assume every link has Ethernet framing.

## Test and Build Signals
Build signals include broad networking compilation. Runtime signals include correct packet-socket protocol binding, Ethernet frame parsing, MTU validation, and protocol dispatch for common EtherTypes.

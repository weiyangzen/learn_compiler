# Research: sources/linux/include/linux/if_arp.h

## Purpose
This header provides kernel-side ARP helpers around the UAPI ARP definitions. It exposes convenient access to an ARP header in an SKB, computes ARP header length for a netdevice, and identifies devices that transmit without a conventional MAC header.

## Important APIs/Data Structures
`arp_hdr()` casts `skb_network_header()` to `struct arphdr`. `arp_hdr_len()` derives the complete ARP packet header size from `dev->addr_len`, with a FireWire-specific layout when enabled. `dev_is_mac_header_xmit()` classifies ARPHRD types such as tunnels, raw IP, PPP, and void/none devices as not needing an L2 MAC header supplied by transmit callers.

## Control Flow
Callers provide an SKB or netdevice. The helpers make simple switch-based decisions on device type and return either a pointer, a computed byte count, or a boolean that controls transmit path behavior.

## Dependencies
It depends on `linux/skbuff.h` for SKB header access and `uapi/linux/if_arp.h` for ARP structures and hardware type constants.

## Integration Points
Networking transmit, BPF redirect, traffic control mirred handling, neighbour/ARP code, and unusual L2 devices rely on the MAC-header classification.

## Risks
The device-type list in `dev_is_mac_header_xmit()` is policy-sensitive; missing a virtual or tunnel ARPHRD type can cause double headers or missing headers. `arp_hdr()` assumes the network header offset is already set.

## Test/Build Signals
Compile coverage comes from networking users. Runtime signals include ARP resolution on Ethernet and FireWire, tunnel/PPP redirect tests, and packet captures showing correct L2 header placement.

# Research: sources/linux/net/bridge/netfilter/ebt_arp.c

## Purpose
This file implements the legacy ebtables `arp` match for ARP and RARP bridge frames. It matches ARP opcode, hardware type, protocol type, IPv4 sender/target addresses, gratuitous ARP, and Ethernet sender/target MAC addresses.

## Important APIs/data structures
The module registers `struct xt_match ebt_arp_mt_reg` and consumes `struct ebt_arp_info`. It uses `skb_header_pointer()` to safely read `struct arphdr`, IPv4 address fields, and MAC fields.

## Control flow
The match first reads the ARP header, then applies each requested field check with `NF_INVF`. IP address checks require ARP protocol length 4 and protocol type IPv4. MAC checks require Ethernet hardware length and type. The check function rejects rules whose containing ebtables entry is not ARP/RARP or inverts the Ethernet protocol, and rejects unknown bitmask or inversion bits.

## Dependencies
It depends on xtables, ebtables bridge headers, ARP/Ethernet constants, and UAPI `ebt_arp.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_ARP` and is invoked by legacy ebtables rules constrained to ARP or RARP EtherTypes.

## Risks
Header offsets vary with ARP hardware/protocol lengths, so the match must reject incompatible lengths before reading address fields. Incorrect rule validation could allow the matcher on non-ARP packets. Masked MAC and IP comparisons must preserve legacy ebtables semantics.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_ARP`. Runtime tests should cover opcode, htype, ptype, source/destination IP masks, source/destination MAC masks, gratuitous ARP, RARP, inversion flags, and truncated ARP payloads.

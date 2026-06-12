# Research: sources/linux/net/bridge/netfilter/ebt_pkttype.c

## Purpose
This file implements the legacy ebtables `pkttype` match, which compares the skb packet type such as host, broadcast, multicast, or otherhost.

## Important APIs/data structures
The module registers `struct xt_match ebt_pkttype_mt_reg` and consumes `struct ebt_pkttype_info`, containing `pkt_type` and `invert`.

## Control flow
Packet matching compares `skb->pkt_type` to the configured value and XORs the result with `invert`. Validation only requires `invert` to be 0 or 1 and intentionally allows any packet type value.

## Dependencies
It depends on xtables, bridge ebtables, skb packet type metadata, and UAPI `ebt_pkttype.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_PKTTYPE` and can be used in legacy ebtables rules after packet type has been classified or adjusted by earlier bridge/NAT logic.

## Risks
Packet type may be changed by targets such as DNAT or redirect, so rule ordering matters. Allowing any packet type preserves flexibility but places value correctness on userspace.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_PKTTYPE`. Runtime tests should match host, broadcast, multicast, otherhost, inversion, and packet-type changes after destination MAC rewrite.

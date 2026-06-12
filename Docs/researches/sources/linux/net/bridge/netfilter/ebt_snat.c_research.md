# Research: sources/linux/net/bridge/netfilter/ebt_snat.c

## Purpose
This file implements the legacy ebtables `snat` target, which rewrites the Ethernet source MAC address and can optionally rewrite the sender hardware address inside ARP payloads.

## Important APIs/data structures
The module registers `struct xt_target ebt_snat_tg_reg` for the `nat` table postrouting hook and consumes `struct ebt_nat_info`. It uses `NAT_ARP_BIT` to encode whether ARP payload rewriting should be skipped.

## Control flow
The target makes the header writable, copies the configured MAC to `eth_hdr(skb)->h_source`, and, for ARP packets without `NAT_ARP_BIT`, reads the ARP header and updates the sender hardware address. It returns the verdict bits from `info->target`. Validation rejects invalid verdicts, base-chain `EBT_RETURN`, and malformed use of `NAT_ARP_BIT`.

## Dependencies
It depends on xtables, bridge ebtables, ARP/Ethernet helpers, netfilter hook constants, and UAPI NAT structures.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_SNAT` and is used by the legacy ebtables `nat` table at bridge postrouting.

## Risks
ARP payload rewrite only checks Ethernet hardware length before storing the sender MAC. Header or payload write failures drop the packet. Operation/verdict bit packing must remain compatible with userspace.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_SNAT`. Runtime checks should rewrite source MACs on non-ARP and ARP frames, test `NAT_ARP_BIT`, invalid target encoding, base-chain return rejection, and postrouting hook restriction.

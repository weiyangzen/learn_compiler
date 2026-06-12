# Research: sources/linux/net/bridge/netfilter/ebt_dnat.c

## Purpose
This file implements the legacy ebtables `dnat` target that rewrites the destination MAC address of bridge frames and adjusts `skb->pkt_type` to match the new destination.

## Important APIs/data structures
The module registers `struct xt_target ebt_dnat_tg_reg` and consumes `struct ebt_nat_info`. It uses `skb_ensure_writable()`, `ether_addr_copy()`, multicast/broadcast address helpers, bridge port lookup, and hook numbers.

## Control flow
The target makes the Ethernet header writable, copies the configured MAC to `h_dest`, sets packet type to broadcast, multicast, host, or otherhost depending on the rewritten address and hook context, and returns the configured target verdict. The check path allows use in `nat` prerouting/local-out or `broute` brouting hooks, rejects invalid target verdicts, and disallows `EBT_RETURN` on base chains.

## Dependencies
It depends on xtables, bridge ebtables, bridge private port lookup, netfilter hook constants, and UAPI NAT target structures.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_DNAT`, used by legacy ebtables `nat` and `broute` tables, and may affect subsequent bridge forwarding or local delivery decisions through `pkt_type`.

## Risks
Incorrect hook/table validation can allow DNAT where bridge device context is unavailable. Packet-type recalculation is subtle for bridge prerouting because it compares against the logical bridge address, while brouting compares against the ingress device. Writable-header failures drop the packet.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_DNAT`. Runtime tests should rewrite to unicast bridge MAC, other unicast, multicast, and broadcast destinations across `nat` prerouting, local-out, and `broute`, including invalid hook/table rejection.

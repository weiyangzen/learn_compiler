# Research: sources/linux/net/bridge/netfilter/ebt_redirect.c

## Purpose
This file implements the legacy ebtables `redirect` target, which rewrites the destination MAC address to the local bridge or ingress device and marks the packet as `PACKET_HOST`.

## Important APIs/data structures
The module registers `struct xt_target ebt_redirect_tg_reg` and consumes `struct ebt_redirect_info`. It uses hook numbers, bridge port lookup, `skb_ensure_writable()`, and Ethernet address copying.

## Control flow
The target makes the Ethernet header writable. In normal bridge prerouting it copies the bridge device MAC to the destination; in brouting it copies the ingress device MAC. It sets `skb->pkt_type` to host and returns the configured verdict. Validation restricts usage to nat prerouting or broute brouting, rejects invalid verdicts, and rejects base-chain `EBT_RETURN`.

## Dependencies
It depends on xtables, bridge ebtables, bridge private port lookup, netfilter hook constants, and UAPI `ebt_redirect.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_REDIRECT` and integrates with legacy ebtables `nat` and `broute` tables to force local delivery or routing behavior.

## Risks
The target assumes a valid bridge port in non-brouting mode. Header write failure drops the packet. Incorrect hook validation could allow use without a meaningful local MAC target.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_REDIRECT`. Runtime checks should redirect in nat prerouting and broute, verify destination MAC and `PACKET_HOST`, test configured verdicts, and reject invalid table/hook combinations.

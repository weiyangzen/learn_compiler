# Research: sources/linux/include/net/netfilter/br_netfilter.h

## Purpose
This header defines bridge netfilter helpers for carrying bridge metadata through skbs and re-entering bridge forwarding after netfilter hooks.

## Important APIs and Data Structures
It provides `nf_bridge_alloc()` for skb bridge info allocation, `nf_bridge_update_protocol()`, `br_nf_hook_thresh()`, encapsulation push helpers, `br_nf_pre_routing_finish_bridge()`, `bridge_parent_rtable()`, `setup_pre_routing()`, and IPv6 validation helpers or stubs depending on IPv6 support.

## Control Flow
Bridge ingress allocates/uses `nf_bridge_info`, records encapsulation/protocol state, passes packets through netfilter hook thresholds, and restores bridge forwarding context after pre-routing. Helpers push saved encapsulation headers before continuing transmission.

## Dependencies
It depends on bridge netfilter skb extension types, sk_buffs, netfilter hook state, routes, netdevices, IPv6 validation when enabled, and kernel memory allocation.

## Integration Points
It integrates the bridge forwarding path with IPv4/IPv6 netfilter hooks and routing metadata needed while bridged packets are inspected by L3 hooks.

## Risks
Bridge/L3 metadata must be restored exactly or bridged packets can be misrouted or malformed. Allocation failure in `nf_bridge_alloc()` drops metadata, and IPv6 validation stubs differ when IPv6 is disabled.

## Test and Build Signals
Build signals include bridge netfilter with IPv4/IPv6 combinations. Runtime signals include bridged packets traversing netfilter hooks, preserved encapsulation headers, and correct pre-routing finish behavior.

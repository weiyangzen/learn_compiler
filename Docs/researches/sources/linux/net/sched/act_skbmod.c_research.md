# Research: sources/linux/net/sched/act_skbmod.c

## Purpose
`act_skbmod.c` implements tc packet data modification focused on Ethernet header fields and ECN marking. It can rewrite destination MAC, source MAC, EtherType, swap MAC addresses, or set congestion experienced on IP packets.

## Important APIs/Data Structures
The action is registered as `act_skbmod_ops`, kind `skbmod`, ID `TCA_ACT_SKBMOD`. Per-action configuration is RCU-managed `struct tcf_skbmod_params`, holding flags, MAC addresses, EtherType, and control action.

Important functions are `tcf_skbmod_act()`, `tcf_skbmod_init()`, `tcf_skbmod_dump()`, and `tcf_skbmod_cleanup()`. Packet operations use `skb_ensure_writable()`, `eth_hdr()`, `ether_addr_copy()`, `skb_protocol()`, `skb_network_header_len()`, and `INET_ECN_set_ce()`.

## Control Flow
Initialization parses `TCA_SKBMOD_PARMS` and optional DMAC, SMAC, and EtherType attributes. It derives local flags, giving `SWAPMAC` and `ECN` exclusive behavior over field-combination edits, creates or replaces the action, validates the control action, allocates parameters, copies configured values, and publishes via RCU.

At runtime, the action updates stats, rejects an immediate configured `TC_ACT_SHOT`, determines the writable edit length, validates that ECN applies only to IPv4/IPv6 or that other edits run only on Ethernet devices, ensures the skb header is writable, performs the selected rewrite or ECN mark, and returns the configured action. Writeability failure increments overlimit qstats and drops.

## Dependencies
The file depends on Ethernet header helpers, ECN helpers, skb writeability, ARPHRD device typing, tc action registration, RCU, and pernet action storage.

## Integration Points
User space configures it through `skbmod` netlink attributes. It integrates with the tc software action path only; this file does not implement a flow offload conversion hook.

## Risks
The flag model permits either a DMAC/SMAC/EtherType combination, `SWAPMAC`, or `ECN`, with later exclusive flags overriding earlier field flags. Non-Ethernet packets silently pass through for L2 edits, and non-IP packets silently pass through for ECN. The action drops on insufficient writable headroom, so cloned or non-linear skbs need coverage. EtherType is stored in network byte order after parsing.

## Test/Build Signals
Build signals include module compilation and `MODULE_ALIAS_NET_ACT("skbmod")`. Runtime tests should cover individual and combined L2 edits, swap behavior, ECN on IPv4 and IPv6, no-op behavior on unsupported protocols/devices, writeability failure drop stats, replacement cleanup, and dump output for configured fields.

# Research: sources/linux/net/sched/act_nat.c

## Purpose
`act_nat.c` implements stateless IPv4 address translation as a tc action. It rewrites source or destination addresses matching an old-address/mask pair and adjusts relevant checksums for TCP, UDP, and ICMP error payloads.

## Important APIs/Data Structures
The action is registered as `act_nat_ops`, kind `nat`, ID `TCA_ID_NAT`. Per-action configuration is an RCU-managed `struct tcf_nat_parms` containing `old_addr`, `new_addr`, `mask`, `flags`, and tc action result.

Important functions are `tcf_nat_init()`, `tcf_nat_act()`, `tcf_nat_dump()`, and `tcf_nat_cleanup()`. Checksum updates use `csum_replace4()` and `inet_proto_csum_replace4()`. Packet writability and bounds are enforced with `pskb_may_pull()` and `skb_try_make_writable()`.

## Control Flow
Initialization parses `TCA_NAT_PARMS`, creates or replaces the action through tc IDR helpers, validates the control action, allocates a new parameter block, and publishes it with `rcu_replace_pointer()`.

At runtime, `tcf_nat_act()` updates stats, reads parameters, exits early if the configured action is `TC_ACT_SHOT`, pulls the IPv4 header, chooses source or destination based on `TCA_NAT_FLAG_EGRESS`, checks the masked address match, rewrites the outer IP address if matched, and adjusts transport or embedded ICMP error checksums where possible. Drops increment qstats and return `TC_ACT_SHOT`; otherwise the configured action is returned.

## Dependencies
The implementation depends on IPv4 header definitions, TCP/UDP/ICMP checksum helpers, skb writeability helpers, tc action core APIs, RCU, and per-network action registration.

## Integration Points
The netlink interface is `TCA_NAT_PARMS` carrying `struct tc_nat`. The action participates in tc classifier chains and pernet action storage like other `act_*` modules. There is no hardware offload setup in this file.

## Risks
The action is IPv4-only and stateless; it does not rewrite ports or maintain conntrack state. ICMP error handling rewrites the embedded IP address and updates the ICMP checksum, but a source comment notes inner checksums are not fixed. Fragmented non-ICMP packets bypass transport checksum adjustment. Incorrect mask or egress flag configuration can silently leave packets unchanged.

## Test/Build Signals
Build signals are module compilation and `MODULE_ALIAS_NET_ACT("nat")`. Runtime tests should cover ingress destination rewrite, egress source rewrite, mask-preserving partial rewrites, TCP and UDP checksum updates including zero UDP checksum behavior, ICMP error embedded-address rewrite, fragments, malformed short packets, dump output, and cleanup of replaced RCU parameters.

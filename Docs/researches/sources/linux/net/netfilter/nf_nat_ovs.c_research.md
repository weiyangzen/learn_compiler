# Research: sources/linux/net/netfilter/nf_nat_ovs.c

## Purpose
`nf_nat_ovs.c` provides NAT execution support for Open vSwitch and TC conntrack actions outside the normal Netfilter hook path.

## Important APIs/data structures
- `nf_ct_nat()` is the exported entry point.
- `nf_ct_nat_execute()` applies one source or destination NAT manipulation using a synthetic hook number.
- The caller-provided `action` bitmask indicates requested source and/or destination NAT and receives the manipulations actually applied.

## Control flow
`nf_ct_nat()` adds a NAT extension for unconfirmed conntracks, determines the correct manipulation from existing NAT status or requested actions, and executes it. Related ICMP/ICMPv6 packets are translated through the NAT reply-translation helpers. New flows initialize NAT from the supplied range when it maps IPs or allocate a null binding otherwise. Established flows call `nf_nat_packet()` directly. If both source and destination NAT are active, it executes the second manipulation as required.

## Dependencies
The file depends on conntrack state, NAT setup/allocation/packet helpers, ICMP and ICMPv6 reply translation, skb protocol detection, IPv6 extension header parsing, and NAT status bits.

## Integration points
Open vSwitch and TC conntrack code call `nf_ct_nat()` to reuse Netfilter NAT semantics from their datapaths. This file bridges action bitmasks into `NF_NAT_MANIP_SRC` and `NF_NAT_MANIP_DST`.

## Risks
Synthetic hook numbers must align with `HOOK2MANIP()` expectations. Related ICMP handling must occur before generic initialization. Dual NAT execution order is subtle, especially for original-direction destination NAT that may require source null binding. The caller must pass correct `commit` and action state.

## Test/build signals
Runtime tests should cover OVS/TC ct nat for new, established, related ICMP/ICMPv6, SNAT-only, DNAT-only, and combined SNAT/DNAT flows. Build coverage requires OVS or TC users plus NAT and IPv6 optional paths.

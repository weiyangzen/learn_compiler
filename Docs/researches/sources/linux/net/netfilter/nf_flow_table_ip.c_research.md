# Research: sources/linux/net/netfilter/nf_flow_table_ip.c

## Purpose
`nf_flow_table_ip.c` is the IPv4/IPv6 software fast path for Netfilter flow tables. It parses flow tuples from packets, applies fast-path NAT, handles TTL/hop-limit and MTU checks, pops and pushes supported encapsulations, handles IP-in-IP tunnels, and transmits packets directly, through neighbor resolution, or through XFRM.

## Important APIs/data structures
- `struct nf_flowtable_ctx` carries input device, protocol offset, header size, and tunnel parsing state during one packet lookup.
- `nf_flow_offload_ip_hook()` and `nf_flow_offload_ipv6_hook()` are exported hook functions.
- `nf_flow_tuple_ip()` and `nf_flow_tuple_ipv6()` build lookup tuples for TCP, UDP, and optionally GRE.
- `nf_flow_offload_forward()` and `nf_flow_offload_ipv6_forward()` perform common post-lookup checks and mutations.
- `struct nf_flow_xmit` describes the output device, Ethernet addresses, encapsulation tuple, and GSO requirements.

## Control flow
The IPv4 hook parses supported encapsulation, extracts the tuple, and looks it up in the table. A hit proceeds through MTU validation, TCP FIN/RST/SYN state checks, dst-cache validation, skb writability, timeout refresh, encapsulation/tunnel pop, NAT address/port updates, TTL decrement, optional accounting, and final transmit selection. Neighbor/XFRM/direct transmit each use different tuple fields: neighbor mode reuses dst cache and neighbor lookup, direct mode uses stored MAC addresses, and XFRM mode sends via `dst_output()`.

The IPv6 hook mirrors the IPv4 control flow with IPv6 header parsing, hop-limit decrement, IPv6 NAT checksum updates, tunnel encapsulation-limit handling, and IPv6 neighbor lookup. Shared helpers push VLAN, PPPoE, IPv4 IPIP, and IPv6-in-IPv6 encapsulation for the reverse path when the stored other tuple requires it.

## Dependencies
The file depends on flow-table core lookups and refresh, NAT port helpers from the core file, conntrack accounting, routing/dst/neighbour APIs, GSO segmentation, VLAN/PPPoE helpers, tunnel offload helpers, IPv4/IPv6 routing and checksum APIs, and optional GRE/IPv6 configuration.

## Integration points
`nf_flow_table_inet.c` and flow-table type registration call these hooks. Route-discovery data from `nf_flow_table_path.c` determines transmit mode, output MAC addresses, MTU, encapsulation arrays, and tunnel metadata consumed here. Hardware offload rule construction in `nf_flow_table_offload.c` attempts to mirror the software transformations implemented in this file.

## Risks
Correctness depends on conservative fallback: fragments, IPv4 options, unsupported protocols, expired dst cache, MTU excess, and TCP close/reopen cases return to the slow path or drop only when mutation failed. Encapsulation offset accounting is delicate because tuple lookup, skb header pop, NAT checksum updates, and tunnel push all rely on the same offset state. GSO packets with encapsulation require segmentation before pushing headers. Neighbor lookup failures trigger teardown to avoid repeated bad fast-path hits.

## Test/build signals
Build coverage should include IPv4, IPv6, GRE conntrack, XFRM, VLAN, PPPoE, GSO, and tunnel configurations. Runtime signals include successful fast forwarding for TCP/UDP IPv4 and IPv6 with SNAT/DNAT, fallback for fragments/options/hop-limit-one packets, correct conntrack accounting when `NF_FLOWTABLE_COUNTER` is set, and no checksum failures after NAT or encapsulation.

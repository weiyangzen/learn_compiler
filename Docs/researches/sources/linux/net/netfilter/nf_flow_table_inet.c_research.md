# Research: sources/linux/net/netfilter/nf_flow_table_inet.c

## Purpose
`nf_flow_table_inet.c` registers IPv4, IPv6, and mixed inet Netfilter flow-table types and dispatches mixed-family packets to the appropriate IPv4 or IPv6 fast path.

## Important APIs/data structures
- `nf_flow_offload_inet_hook()` is the mixed-family hook that inspects skb protocol, VLAN, or PPPoE encapsulation.
- `nf_flow_rule_route_inet()` selects IPv4 or IPv6 hardware-offload rule construction based on `flow_offload_tuple.l3proto`.
- `flowtable_inet`, `flowtable_ipv4`, and `flowtable_ipv6` are `struct nf_flowtable_type` registrations with `.init`, `.setup`, `.action`, `.free`, and `.hook` callbacks.

## Control flow
The inet hook first normalizes the visible packet protocol. For VLAN it pulls enough MAC header to read `h_vlan_encapsulated_proto`; for PPPoE it asks `nf_flow_pppoe_proto()`; otherwise it uses `skb->protocol`. IPv4 packets are passed to `nf_flow_offload_ip_hook()`, IPv6 packets to `nf_flow_offload_ipv6_hook()`, and unsupported protocols continue through the normal Netfilter path.

At module init, the file registers the IPv4, IPv6, and inet flow-table types with nftables. Exit unregisters them in reverse mixed/single order.

## Dependencies
This file depends on `nf_flow_table_core.c` for table initialization/free, `nf_flow_table_offload.c` for offload setup and route actions, and `nf_flow_table_ip.c` for IPv4/IPv6 packet hooks. It also depends on VLAN and PPPoE parsing helpers exposed through flow-table headers.

## Integration points
nftables autoloads these flow-table types via `MODULE_ALIAS_NF_FLOWTABLE()` for `AF_INET`, `AF_INET6`, and `NFPROTO_INET`. The inet type is the bridge between nftables mixed-family flowtables and the protocol-specific fast paths.

## Risks
The hook only peeks at one layer of VLAN or PPPoE to choose IPv4 versus IPv6; deeper encapsulation handling is delegated later. If the skb cannot be pulled enough to inspect VLAN headers, it returns `NF_ACCEPT`, preserving correctness at the cost of bypassing offload. The route-action selector must match tuple family constants exactly or hardware rule generation fails.

## Test/build signals
Build signals include successful module compilation with IPv4-only, IPv6-enabled, and inet nftables configurations. Runtime tests should create IPv4, IPv6, and inet nftables flowtables, then verify VLAN and PPPoE packets either offload correctly or fall back without drops.

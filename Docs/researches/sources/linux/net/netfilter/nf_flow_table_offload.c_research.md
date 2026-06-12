# Research: sources/linux/net/netfilter/nf_flow_table_offload.c

## Purpose
`nf_flow_table_offload.c` translates software flow-table entries into TC flower offload rules, manages asynchronous add/delete/stat workqueues, binds flowtables to device offload blocks, and mirrors route/NAT/encapsulation actions into hardware-compatible `flow_action` entries.

## Important APIs/data structures
- `struct flow_offload_work` captures one asynchronous command, target `nf_flowtable`, and `flow_offload`.
- `struct nf_flow_rule` wraps flower match keys, masks, dissector layout, and allocated flow rule actions.
- `nf_flow_rule_route_ipv4()` and `nf_flow_rule_route_ipv6()` build action lists for route, NAT, checksum, encapsulation, and redirect.
- `nf_flow_table_offload_setup()` binds or unbinds a flowtable to direct `ndo_setup_tc` or indirect offload providers.
- `nf_flow_offload_add()`, `nf_flow_offload_del()`, and `nf_flow_offload_stats()` enqueue hardware operations.

## Control flow
Rule allocation builds a flower match from the tuple: ingress ifindex, VLAN/CVLAN when applicable, L3 addresses, L4 protocol, ports, TCP FIN/RST mask, and optional lightweight tunnel keys. The route action appends tunnel decap/encap, Ethernet source/destination mangles, VLAN/PPPoE pop and push, NAT address/port mangles, IPv4 checksum action, and final redirect.

Flow add work allocates original and reply rules, installs the original direction and optionally the reply direction when `NF_FLOW_HW_BIDIRECTIONAL` is set, then marks conntrack with `IPS_HW_OFFLOAD_BIT`. Delete work clears that bit, sends destroy commands, and marks the flow hardware-dead. Stats work queries providers, refreshes flow timeout based on `lastused`, and adds packet/byte counters to conntrack when enabled.

## Dependencies
The file depends on TC flower offload, flow block APIs, workqueues, netdevice offload callbacks, tunnel metadata, conntrack accounting, neighbor/dst lookup, and flow-table core flags and timeout helpers.

## Integration points
`nf_flow_table_core.c` calls this file for offload add/delete/stats/flush/init/exit. `nf_flow_table_inet.c` and protocol flowtable types use the exported route action callbacks. Netdevice bind/unbind paths call `nf_flow_table_offload_setup()` from nftables flowtable setup code.

## Risks
The action limit is fixed at `NF_FLOW_RULE_ACTION_MAX`; complex NAT plus tunnel plus double encapsulation can run out of action slots. Device references acquired for redirect actions must be released when temporary rule objects are destroyed. Hardware pending/dying/dead flags serialize asynchronous work; missed flag transitions can leak hardware rules or block refreshes. Software and hardware transformations must stay equivalent, especially for NAT port bit masks, VLAN ingress hardware tags, and lightweight tunnels.

## Test/build signals
Build coverage should include `CONFIG_NF_FLOW_TABLE_HW`, TC flower, indirect block providers, tunnel offload, IPv6, and PPPoE/VLAN action support. Runtime tests should validate rule installation/removal on capable NICs or virtual TC providers, stats refresh, bidirectional offload, flush on table free, and fallback to XDP setup when hardware offload is disabled.

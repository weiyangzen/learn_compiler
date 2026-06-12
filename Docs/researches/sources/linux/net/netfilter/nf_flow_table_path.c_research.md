# Research: sources/linux/net/netfilter/nf_flow_table_path.c

## Purpose
`nf_flow_table_path.c` derives the forward and reverse route metadata needed to install a conntrack entry into a flow table. It records dst entries, ingress devices, output devices, encapsulation stacks, tunnel metadata, transmit type, and direct-forward MAC addresses.

## Important APIs/data structures
- `nft_flow_route()` is the exported route builder used by nftables flow offload.
- `struct nf_flow_route` is populated for both conntrack directions.
- `struct nft_forward_info` is a local summary of a `net_device_path_stack`.
- `nft_dev_fill_forward_path()`, `nft_dev_path_info()`, and `nft_dev_forward_path()` convert dst/neighbour/device path information into flow route fields.

## Control flow
`nft_flow_route()` holds the current skb dst, computes the opposite-direction route with `nf_route()`, then initializes both directions with default dst-cache based forwarding. For neighbor transmit paths it attempts to discover a device forward path, including bridge, VLAN, DSA, PPPoE, and tunnel elements. If the discovered ingress device is part of the nftables flowtable hook list, it records ingress encapsulation and may switch the route to direct transmit with stored source/destination MAC addresses.

Tunnel path discovery may replace a route dst by routing to the tunnel endpoint, then stores reversed tunnel addresses for the opposite tuple. Bridge VLAN modes adjust encapsulation arrays or mark ingress VLANs as hardware-untagged.

## Dependencies
The file depends on nftables packet metadata, conntrack tuples, routing, dst/neighbour lookup, netdevice path discovery, bridge/VLAN/PPPoE/tunnel path metadata, and flowtable hardware-offload flags.

## Integration points
nftables flow-offload expression setup calls `nft_flow_route()` before `flow_offload_route_init()`. The resulting route data is consumed by `nf_flow_table_core.c`, `nf_flow_table_ip.c`, and `nf_flow_table_offload.c` for software forwarding and hardware rule construction.

## Risks
Direct transmit is only valid when the output path is well understood and the ingress device belongs to the flowtable hook list. Neighbor entries must be valid before MAC addresses are recorded. Encapsulation depth is capped by `NF_FLOW_TABLE_ENCAP_MAX`; exceeding it invalidates direct-path extraction. Tunnel route replacement must release the previous dst and preserve correct reverse tunnel addresses.

## Test/build signals
Useful runtime tests include flow offload across plain routed paths, bridge VLAN tag/untag/keep modes, PPPoE, DSA paths, and IP tunnel paths. Build signals require netdevice path APIs and nftables flowtable support.

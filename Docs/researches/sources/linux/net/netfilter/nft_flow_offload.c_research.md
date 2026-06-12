# Research: sources/linux/net/netfilter/nft_flow_offload.c

## Purpose
`nft_flow_offload.c` implements the `flow_offload` expression, adding eligible conntracked flows to an nft flowtable for software or hardware flow offload.

## Important APIs/data structures
The private structure is `struct nft_flow_offload`, storing an `nft_flowtable *`. Key functions are `nft_flow_offload_eval()`, `nft_flow_offload_init()`, `nft_flow_offload_validate()`, `flow_offload_ct_tcp()`, and `flow_offload_netdev_event()`.

## Control flow
Init looks up the named flowtable, increments its use counter, stores it, and obtains conntrack namespace support. Validate limits use to IPv4, IPv6, or inet forward hooks. Evaluation skips IPsec and IPv4 options, requires a confirmed conntrack entry, accepts TCP only when established and not FIN/RST, accepts UDP, and optionally GRE without NAT or keys. It rejects helper, sequence-adjusted, and NAT-clash connections. It sets `IPS_OFFLOAD_BIT`, resolves a bidirectional flow route, allocates a flow object, initializes route data, relaxes TCP window validation, marks hardware bidirectional offload, and adds the flow. Failures clear the offload bit and set `NFT_BREAK`.

## Dependencies
The file depends on nf_conntrack, nf_flow_table, flow route helpers, netdevice notifier APIs, TCP/IP parsing, and nft flowtable lifecycle helpers.

## Integration points
It registers expression name `flow_offload`. Activation/deactivation restores or drops flowtable use counts through nf_tables transaction helpers. A netdevice notifier cleans flowtable entries on `NETDEV_DOWN`.

## Risks
Eligibility checks are conservative because conntrack stops seeing all packets after offload. Setting and clearing `IPS_OFFLOAD_BIT` must be exact on failure paths. Route references are manually released on allocation failures. TCP liberal mode affects conntrack validation for the flow. Device-down cleanup is required to prevent stale offload routes.

## Test/build signals
Runtime tests should cover TCP established, TCP FIN/RST rejection, UDP offload, GRE conditions, flows with helpers/NAT clash/seqadj, forward-hook validation, missing flowtable lookup, and netdevice down cleanup. Build should register the notifier and expression.

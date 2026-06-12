# Research: sources/linux/include/net/netfilter/nf_flow_table.h

## Purpose
Defines the netfilter flow-table offload interface: flow keys, tuples, route metadata, software lookup tables, garbage-collection hooks, device offload callbacks, XDP setup, and packet hook entry points for accelerated IPv4 and IPv6 forwarding.

## Important APIs/Data Structures
`struct nf_flowtable_type` supplies family-specific init, GC, setup, action, free/get/put, and hook callbacks. `struct nf_flowtable` owns the rhashtable, delayed GC work, flow block, lock, flags, priority, type, and network namespace. `struct flow_offload_tuple`, `struct flow_offload_tuple_rhash`, and `struct flow_offload` encode original/reply flow keys, conntrack ownership, timeout, flags, NAT state, xmit type, encapsulation, tunnel, MTU, and destination or direct-output information. `struct nf_flow_route` is the route-building handoff from nftables to flow entries. Inline helpers include `nf_flowtable_hw_offload()`, flow-block callback add/delete helpers, timeout delta calculation, PPPoE inner protocol parsing, and per-net flow-table stat macros.

## Control Flow
Control flow starts with route discovery through `nft_flow_route()`, allocation via `flow_offload_alloc()`, route materialization with `flow_offload_route_init()`, then insertion into `nf_flowtable.rhashtable` by `flow_offload_add()`. Datapath hooks `nf_flow_offload_ip_hook()` and `nf_flow_offload_ipv6_hook()` look up tuples and apply NAT port rewrites or forwarding metadata. Slow paths refresh timeouts, run GC, tear down flows, clean flows by device, flush hardware offloads, and coordinate driver callbacks under `flow_block_lock`.

## Dependencies
Depends on conntrack tuple direction values, `struct nf_conn`, rhashtable, flow dissector/offload objects, dst entries, net devices, PPPoE constants, delayed work, BTF-dependent BPF registration, and optional procfs statistics.

## Integration Points
nftables flowtables embed `struct nf_flowtable`; netfilter hook registration uses the family-specific `nf_flowtable_type`; hardware drivers consume flow block callbacks and `nf_flow_rule` actions; XDP setup and device cleanup connect flow tables to netdevice lifetime; per-net counters integrate with `struct netns_ft`.

## Risks
Tuple key fields above the `__hash` marker must stay synchronized with hashing and lookup semantics. Flow-block callback reference handling must pair add/delete with optional type get/put callbacks. Offload flags distinguish pending, dying, dead, bidirectional, and established hardware state, so missed transitions can leak hardware rules or forward stale flows. PPPoE parsing assumes enough linear data after `pskb_may_pull()`.

## Test/Build Signals
Build signals require `CONFIG_NF_FLOW_TABLE` and optional `CONFIG_NF_FLOW_TABLE_PROCFS`, BTF, and module combinations. Runtime signals include successful flow insertion/lookup/refresh, GC cleanup on timeout or device removal, correct NAT port rewrites, hardware offload setup callbacks, and flow-table stat counter movement.

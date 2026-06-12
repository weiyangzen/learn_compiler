# Research: sources/linux/net/netfilter/nf_flow_table_core.c

## Purpose
`nf_flow_table_core.c` implements the shared lifecycle for Netfilter flow-table entries: allocation from conntrack state, route binding, rhashtable insertion and lookup, timeout refresh, software garbage collection, hardware offload coordination, NAT port rewrites, per-net initialization, and module setup/teardown.

## Important APIs/data structures
- `struct flow_offload` owns two `tuplehash` entries, one for each conntrack direction, plus flags such as `NF_FLOW_SNAT`, `NF_FLOW_DNAT`, `NF_FLOW_CLOSING`, `NF_FLOW_TEARDOWN`, `NF_FLOW_HW`, and hardware dying/dead state.
- `struct flow_offload_tuple` stores L3/L4 tuple keys, ingress ifindex, route output data, encapsulation/tunnel metadata, MTU, transmit type, and optional dst cache.
- `flow_offload_alloc()`, `flow_offload_route_init()`, `flow_offload_add()`, `flow_offload_lookup()`, `flow_offload_refresh()`, `flow_offload_teardown()`, and `flow_offload_free()` are the central exported flow entry APIs.
- `nf_flow_table_init()`, `nf_flow_table_free()`, `nf_flow_table_cleanup()`, and `nf_flow_table_gc_cleanup()` manage a `struct nf_flowtable`.
- `nf_flow_snat_port()` and `nf_flow_dnat_port()` perform transport port updates for fast-path NAT.

## Control flow
Flow allocation copies the original and reply conntrack tuples into flow-table tuples and mirrors NAT status bits into flow flags. Route initialization consumes `struct nf_flow_route` dst references, fills MTU, ingress encapsulation, transmit type, output MAC/ifindex, and dst cache data. `flow_offload_add()` inserts both directional tuplehash nodes into the rhashtable, refreshes conntrack to a long timeout, and queues hardware offload if enabled.

Lookups use the tuple key up to the `__hash` boundary and reject flows already in teardown or backed by dying conntracks. The delayed GC worker iterates only original-direction entries, tears down expired or custom-GC flows, extends conntrack timeouts for active offloaded flows, drains hardware offload state, and fetches hardware stats when needed. Table free cancels GC, flushes offload workqueues, marks remaining flows for teardown, runs GC, then destroys the rhashtable.

## Dependencies
This file depends on rhashtable, conntrack core/l4 timeout state, dst references, per-net operations, procfs helpers, and flow-table offload helpers. It calls into `nf_flow_table_offload.c` for hardware add/delete/stats/flush/init/exit and into BPF registration via `nf_flow_register_bpf()`.

## Integration points
Flow-table type modules call `nf_flow_table_init()` and `.free = nf_flow_table_free`. nftables flow-offload expressions use `flow_offload_alloc()`, `flow_offload_route_init()`, and `flow_offload_add()`. Packet fast paths call `flow_offload_lookup()` and `flow_offload_refresh()`. Device unregister/down paths use `nf_flow_table_cleanup()` to tear down flows tied to a netdevice.

## Risks
The rhashtable has two entries per flow, so partial insertion failure must remove the first entry. Conntrack timeout repair is subtle because offloaded traffic bypasses normal conntrack refresh and TCP validation state must be reset before returning to the slow path. Hardware offload flags have a multi-step lifecycle; deleting a software flow before hardware reports `NF_FLOW_HW_DEAD` could leave stale device rules. Dst references are retained only for neighbor/XFRM transmit types and must be released exactly once.

## Test/build signals
Build coverage should include `CONFIG_NF_FLOW_TABLE`, procfs-enabled and procfs-disabled builds, IPv4/IPv6 conntrack, and hardware-offload-enabled configurations. Runtime signals include `/proc/net/stat/nf_flowtable` counters, absence of rhashtable warnings during add/remove, conntrack timeout preservation under idle offloaded flows, and correct cleanup after device removal or module unload.

# Research: sources/linux/net/openvswitch/flow_table.c

## Purpose
`flow_table.c` implements Open vSwitch flow allocation, masked lookup, UFID lookup, mask caching, table rehashing, flow insertion/removal, mask rebalance, and cache lifecycle. It is the datapath's in-kernel lookup engine.

## Important APIs/Data Structures
- `flow_cache` and exported `flow_stats_cache` back `struct sw_flow` and `struct sw_flow_stats` allocation.
- `ovs_flow_alloc()` allocates a flow, initializes default stats, and attaches the CPU-used mask.
- `ovs_flow_mask_key()` applies a mask over a configured byte range of `sw_flow_key`.
- `table_instance` helpers allocate, insert, copy, rehash, expand, and destroy hash buckets.
- `mask_array` helpers allocate, grow/shrink, reset usage counters, add/remove masks, and rebalance by usage.
- `mask_cache` helpers allocate and resize the per-CPU skb-hash-to-mask-index cache.
- Lookup APIs include `ovs_flow_tbl_lookup_stats()`, `ovs_flow_tbl_lookup()`, `ovs_flow_tbl_lookup_exact()`, and `ovs_flow_tbl_lookup_ufid()`.
- Mutation APIs include `ovs_flow_tbl_init()`, `ovs_flow_tbl_insert()`, `ovs_flow_tbl_remove()`, `ovs_flow_tbl_flush()`, and `ovs_flow_tbl_destroy()`.

## Control Flow
Initialization allocates a primary table, a UFID table, a mask array, and a per-CPU mask cache. Insert first finds or creates a compatible mask, then inserts the masked key into the primary hash table and optional UFID into a separate hash table. Lookup tries the per-CPU mask cache for a likely mask index, then scans masks if needed. Removal unlinks table nodes and decrements mask references; flush swaps in fresh tables before freeing old flows.

## Dependencies
The file depends on `flow.h`, `datapath.h`, and `flow_netlink.h`, plus kernel RCU, hlist, jhash, cpumask, sort, and networking headers. Action memory cleanup is delegated to `ovs_nla_free_flow_actions()`.

## Integration Points
Packet processing uses `ovs_flow_tbl_lookup_stats()` for fast path lookup and mask/cache hit accounting. Netlink flow commands use exact/UFID lookup, insert, remove, dump, flush, and mask-cache resize functions. `flow.c` relies on the stats cache created here.

## Risks
Correctness depends on RCU publication and `ovs_mutex` ownership: table instances, mask arrays, and mask caches are replaced while readers may still hold old versions. Mask ranges must be word-aligned because lookup compares `long` chunks. The local source text contains duplicated declarations such as a repeated `struct hlist_head *head;` in `ovs_flow_tbl_lookup_ufid()`, which is a direct build-risk signal in this repository copy.

## Test/Build Signals
Build-time signals include the `BUILD_BUG_ON()` alignment checks in `ovs_flow_init()` and compiler diagnostics around duplicated locals. Runtime signals include correct masked and UFID lookup after insert/remove, flow dump traversal across bucket boundaries, table expansion/rehash under load, mask cache hit behavior, mask rebalance ordering, and RCU-safe cleanup under concurrent packet lookup.

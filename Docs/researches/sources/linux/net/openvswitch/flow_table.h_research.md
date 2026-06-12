# Research: sources/linux/net/openvswitch/flow_table.h

## Purpose
`flow_table.h` declares the in-kernel Open vSwitch flow table implementation. It exposes allocation, lookup, insertion, removal, flushing, mask-cache management, UFID lookup, and mask rebalancing APIs.

## Important APIs/Data Structures
`struct table_instance` is a hash table instance with buckets, RCU head, node version, and hash seed. `struct flow_table` owns the key table, UFID table, mask cache, mask array, counts, and rehash timestamp.

`struct mask_array` stores the active mask set plus per-CPU usage counters. `struct mask_cache` is a per-CPU cache from SKB hash to likely mask index. `struct mask_count` and `struct mask_array_stats` support periodic mask reordering.

Public APIs include `ovs_flow_tbl_init()`, `ovs_flow_tbl_destroy()`, `ovs_flow_tbl_flush()`, `ovs_flow_tbl_insert()`, `ovs_flow_tbl_remove()`, `ovs_flow_tbl_lookup_stats()`, exact and UFID lookup helpers, mask-cache resize/count helpers, `ovs_flow_mask_key()`, and `ovs_flow_masks_rebalance()`.

## Control Flow
Datapaths initialize a `flow_table`, then insert `sw_flow` entries with a mask. Packet lookup calls `ovs_flow_tbl_lookup_stats()` with an extracted key and SKB hash; control paths use exact and UFID lookups. Deletion removes entries from hash tables, decrements mask references, and frees flow memory after RCU grace periods.

## Dependencies
The header depends on kernel hash/list/RCU primitives, Open vSwitch UAPI types, tunnel types, and `flow.h`.

## Integration Points
`flow_table.c` implements the declarations. Datapath flow command code installs and removes flows through these APIs. Packet processing uses lookup APIs after `flow.c` extracts keys. Netlink code is used indirectly because `struct sw_flow` owns `sw_flow_actions` allocated by `flow_netlink.c`.

## Risks
The table exposes RCU-managed structures that require correct caller locking: packet lookups run under RCU and sometimes BH-disabled contexts, while mutation requires `ovs_mutex`. Misusing exact lookup or mask-cache resize outside expected locks can race with mask-array replacement.

## Test/Build Signals
Build signals include type consistency with `flow.h`. Runtime signals include correct masked lookup hits, UFID lookup, flow dump progression, table flush, mask cache resize, mask rebalance, and no RCU use-after-free under concurrent packet lookup and flow updates.

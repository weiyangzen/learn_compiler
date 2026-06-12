# Research: sources/linux/net/bridge/br_vlan.c

## Purpose
This file implements the bridge VLAN database and the runtime VLAN filtering path for bridge devices and bridge ports. It owns VLAN add/delete/flush, PVID and untagged flag handling, bridge VLAN protocol/default PVID settings, per-VLAN statistics, rtnetlink VLAN database messages, and carrier propagation for VLAN upper devices using bridge binding.

## Important APIs/data structures
The central data structures are `struct net_bridge_vlan_group` and `struct net_bridge_vlan`. VLANs are indexed in `vlan_hash` using `br_vlan_rht_params` and kept in ordered `vlan_list` lists for dumping and range notifications. Important exported or cross-file APIs include `br_vlan_add()`, `br_vlan_delete()`, `nbp_vlan_add()`, `nbp_vlan_delete()`, `br_allowed_ingress()`, `br_allowed_egress()`, `br_handle_vlan()`, `br_should_learn()`, `br_vlan_notify()`, `br_vlan_get_pvid_rcu()`, `br_vlan_get_proto()`, and `br_vlan_rtnl_init()`.

## Control flow
VLAN creation enters through bridge or port helpers, allocates a VLAN entry, optionally creates or references a master VLAN, programs switchdev or fallback 8021q filters, inserts local FDB state, initializes multicast/state/statistics context, publishes the entry in the rhashtable/list, and commits PVID/untagged flags. Packet ingress marks filtered packets, resolves explicit tags or PVIDs, checks VLAN state, updates RX stats, and may retag untagged or priority-tagged frames. Egress checks the egress port VLAN, updates TX stats, strips tags for untagged VLANs unless TX forwarding offload owns that work, and applies tunnel egress handling. Rtnetlink handlers parse `RTM_NEWVLAN`, `RTM_DELVLAN`, and `RTM_GETVLAN`, process ranges, options, and global options, then notify `RTNLGRP_BRVLAN`.

## Dependencies
The file depends on bridge private APIs, switchdev VLAN operations, 8021q `vlan_vid_add()`/`vlan_vid_del()`, rhashtable, rtnetlink, multicast VLAN contexts, MST state, FDB helpers, and tunnel helpers declared through `br_private_tunnel.h`.

## Integration points
It integrates with bridge netlink configuration, port registration, forwarding/learning paths, switchdev offload, multicast snooping, MST, VLAN tunnel mapping, bridge upper VLAN devices, and external callers that query bridge VLAN state through exported symbols.

## Risks
Reference balance between port VLANs and master VLANs is critical because master VLANs are freed only after refcount teardown and RCU grace periods. PVID updates use memory barriers and cached PVID state, so ordering bugs can affect lockless ingress. Switchdev fallback paths must unwind FDB, device-filter, stats, and multicast state consistently. Rtnetlink range processing can partially mutate multiple VLANs before an error. VLAN protocol changes must roll back newly programmed device filters on failure.

## Test/build signals
Build coverage should include bridge VLAN filtering, switchdev-enabled and non-switchdev builds, multicast snooping, MST, and VLAN tunnel options. Runtime signals include `bridge vlan add/del/show`, default PVID changes with filtering disabled, ingress/egress tagged and untagged forwarding, stats dumps, bridge binding carrier changes, and rtnetlink VLAN database range operations.

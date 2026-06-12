# Research: sources/linux/drivers/net/vxlan/vxlan_vnifilter.c

## Purpose

`vxlan_vnifilter.c` implements VNI filtering for VXLAN collect-metadata mode. It lets a single VXLAN device accept and account for an explicit set or range of VNIs, optionally with per-VNI multicast/remote group addresses. It registers PF_BRIDGE tunnel rtnetlink handlers for VNI filter add, delete, and dump operations, maintains per-VNI socket hash membership, updates default FDB entries for VNI remotes, and maintains per-VNI packet/drop/error statistics.

## Important APIs/Data Structures

The public functions are `vxlan_vnigroup_init()`, `vxlan_vnigroup_uninit()`, `vxlan_vnifilter_init()`, `vxlan_vnifilter_uninit()`, `vxlan_vnifilter_count()`, `vxlan_vs_add_vnigrp()`, `vxlan_vs_del_vnigrp()`, and `vxlan_vnilist_update_group()`.

The rhashtable parameters `vxlan_vni_rht_params` key `struct vxlan_vni_node` objects by VNI. Each node carries socket hlist nodes for IPv4 and IPv6, an ordered list node, a remote group address, per-CPU stats, and RCU lifetime. A `struct vxlan_vni_group` owns the rhashtable, ordered VNI list, and VNI count. Netlink policies parse `VXLAN_VNIFILTER_ENTRY_START`, `END`, and optional IPv4/IPv6 group attributes.

## Control Flow

Device initialization calls `vxlan_vnigroup_init()` when `VXLAN_F_VNIFILTER` is configured, allocating the group, initializing the rhashtable and list, and assigning it to the device. Device uninit calls `vxlan_vnigroup_uninit()`, which removes all VNI nodes from the hash, socket hlist, ordered list, sends delete notifications, destroys the hash, and frees the group.

Socket integration occurs when a VXLAN device opens. `vxlan_vs_add_vnigrp()` adds every configured VNI node to the new socket's VNI hash bucket for IPv4 or IPv6; `vxlan_vs_del_vnigrp()` removes them. Individual add/delete while a running device is up uses `vxlan_vs_add_del_vninode()`.

Netlink add/delete enters through `vxlan_vnifilter_process()`. It validates the target device, checks that the device is a VXLAN device with VNI filtering enabled, iterates nested VNI filter entries, and calls `vxlan_process_vni_filter()`. That parser extracts start/end VNI and optional group address, rejects missing VNI ranges and multicast groups without a local interface, then calls `vxlan_vni_add_del()` for every VNI in the range.

`vxlan_vni_add()` updates an existing node when present or rejects VNIs already used by another VXLAN device. It allocates per-CPU stats, inserts into the rhashtable and sorted list, attaches the node to socket hash buckets when running, updates the per-VNI/default FDB remote via `vxlan_vni_update_group()`, and sends a RTM_NEWTUNNEL notification when changed. `vxlan_vni_del()` deletes the per-VNI default group/FDB state, removes hash/list/socket membership, sends RTM_DELTUNNEL, and RCU-frees the node.

`vxlan_vni_update_group()` reconciles per-VNI remote group state. It creates or deletes all-zero default FDB entries for the VNI, updates the node's remote group, and joins/leaves multicast groups while the device is up. `vxlan_vnilist_update_group()` performs a similar update for VNI nodes that inherit the device default remote group when the default group changes. Stats are updated by `vxlan_vnifilter_count()` from VXLAN RX/TX paths and dumped by `vxlan_vnifilter_dump()` / `vxlan_vnifilter_dump_dev()`; the dump path coalesces contiguous VNI ranges with identical group addresses when stats are not requested.

## Dependencies

The file depends on rhashtable, RTNL, net namespaces, sockets, per-CPU stats, netlink tunnel messages, and the shared VXLAN private header. It calls FDB update/delete functions from `vxlan_core.c`, multicast membership helpers from `vxlan_multicast.c`, and VNI-in-use validation from core configuration logic. It uses RCU and RTNL conventions to protect VNI node lifetime and socket hash membership.

## Integration Points

VNI filters are initialized from `vxlan_core.c` device initialization, attached to UDP sockets from `vxlan_core.c` socket setup, queried from `vxlan_core.c` RX VNI lookup, and counted from core RX/TX/drop/error paths. Multicast integration occurs on VNI group add/delete/update and during device open/close through `vxlan_multicast.c`. Netlink integration is through registered handlers for `RTM_GETTUNNEL`, `RTM_NEWTUNNEL`, and `RTM_DELTUNNEL` in the PF_BRIDGE family, with notifications on `RTNLGRP_TUNNEL`.

## Risks

VNI range operations loop one VNI at a time, so large ranges can be expensive and can fail partially after earlier VNIs have been added or deleted. Per-VNI group updates mutate FDB and multicast state; failures after FDB changes or group joins can leave partial state if rollback is incomplete. The sorted VNI list and rhashtable must remain consistent across add/delete and RCU free. Stats dumping uses per-CPU u64 sync primitives; incorrect reads would produce torn counters. The socket hash membership must track both IPv4 and IPv6 sockets and must be removed before freeing nodes. Multicast group decisions depend on default remote ifindex and shared group-use checks.

## Test/Build Signals

Build signals include VXLAN with collect-metadata and rtnetlink tunnel support; IPv6 paths are conditional. Runtime tests should create a collect-metadata VXLAN with VNI filtering, add/delete single VNIs and ranges, dump with and without stats, configure IPv4 and IPv6 per-VNI groups, update inherited default groups, open/close the device with existing VNI filters, verify packet acceptance only for configured VNIs, and check per-VNI RX/TX/drop/error counters. Error tests should cover duplicate VNI use, missing local interface for multicast groups, invalid range attributes, deleting absent VNIs, and namespace/device teardown.

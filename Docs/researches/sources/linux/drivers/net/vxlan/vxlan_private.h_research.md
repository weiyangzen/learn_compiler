# Research: sources/linux/drivers/net/vxlan/vxlan_private.h

## Purpose

`vxlan_private.h` is the private cross-file contract for the VXLAN driver implementation. It defines per-net and FDB state shared by VXLAN source files, provides inline helpers for socket/VNI hash buckets and VXLAN address netlink handling, and declares the functions implemented by `vxlan_core.c`, `vxlan_vnifilter.c`, `vxlan_multicast.c`, and `vxlan_mdb.c`.

## Important APIs/Data Structures

`struct vxlan_net` stores per-network-namespace VXLAN state: the device list, UDP socket hash buckets protected by RTNL, and a nexthop notifier block. `struct vxlan_fdb_key` keys forwarding entries by Ethernet address and VNI. `struct vxlan_fdb` stores forwarding entries in an rhashtable and hlist, tracks update/use timestamps, state, flags, remotes, nexthop linkage, and the owning VXLAN device under RCU. `NTF_VXLAN_ADDED_BY_USER` is a private FDB flag marking user-added entries.

Inline helpers include `vni_head()` for choosing a socket's VNI hash bucket, `vs_head()` for choosing the namespace socket bucket by UDP port, `first_remote_rcu()` and `first_remote_rtnl()` for fetching the first non-nexthop remote, address equality and netlink get/put helpers for IPv4/IPv6 or IPv4-only builds, `vxlan_addr_is_multicast()`, `vxlan_addr_size()`, and `vxlan_vnifilter_lookup()`.

The prototype surface includes FDB creation/update/delete/transmit helpers, VNI-filter lifecycle/statistics/group update helpers, multicast join/leave/group-use helpers, and MDB netdevice/transmit/init/fini helpers.

## Control Flow

The header has no standalone runtime flow, but it shapes the driver flow across compilation units. `vxlan_core.c` calls FDB helpers locally and uses prototypes to invoke multicast, VNI-filter, and MDB code. `vxlan_vnifilter_lookup()` dereferences the per-device VNI group under RTNL and performs rhashtable lookup against the shared `vxlan_vni_rht_params`. Address helper variants are selected at compile time: IPv6-enabled builds compare families and support IPv6 netlink attributes; non-IPv6 builds reject IPv6-sized attributes and operate on IPv4 addresses only.

## Dependencies

The header depends on `linux/rhashtable.h` and on VXLAN, netdevice, skb, netlink, and address types supplied by the including translation units and public VXLAN headers. It imports external globals from `vxlan_core.c` and `vxlan_vnifilter.c`: `vxlan_net_id`, `all_zeros_mac`, and `vxlan_vni_rht_params`.

## Integration Points

Every listed VXLAN C file includes this header. It is the shared ABI inside the driver directory: `vxlan_core.c` exports FDB and transmit functions used by `vxlan_mdb.c` and `vxlan_vnifilter.c`; `vxlan_multicast.c` consumes namespace/device/socket state; `vxlan_vnifilter.c` exports VNI group operations and stats used by core RX/TX; and `vxlan_mdb.c` exports bridge MDB netdev ops and multicast transmit helpers used by core TX and device lifecycle.

## Risks

The inline helpers encode locking assumptions. `first_remote_rcu()` requires RCU-safe traversal and returns `NULL` for nexthop-backed FDB entries; callers must not assume a remote list exists for every FDB. `first_remote_rtnl()` assumes RTNL or equivalent mutation exclusion. `vxlan_vnifilter_lookup()` uses `rcu_dereference_rtnl()` and is not a generic lockless lookup helper. IPv4-only builds intentionally reject IPv6 netlink addresses, so callers must propagate `-EAFNOSUPPORT`. Changing shared structs or prototypes can silently break multiple VXLAN files and exported symbol behavior.

## Test/Build Signals

Build signals include successful compilation of all VXLAN translation units in both IPv6-enabled and IPv6-disabled configurations. Functional signals are indirect: FDB add/delete/update, multicast join/leave, VNI filter add/delete/dump, MDB add/delete/transmit, and collect-metadata RX/TX all exercise this header's helpers and contracts. Static analysis should pay particular attention to RCU/RTNL use around the inline helpers and to address-family handling in netlink parsing.

# Research: sources/linux/net/bridge/br_private.h

## Purpose

`br_private.h` is the central private contract for the Linux bridge implementation. It defines the core bridge, port, VLAN, FDB, multicast database, packet control block, option, and helper types used across bridge source files, and it declares the internal APIs that connect device setup, forwarding, FDB, VLAN, multicast, STP, netlink, sysfs, switchdev, MRP, CFM, netfilter, and neighbor suppression.

## Important APIs/Data Structures

The most important structures are `struct net_bridge`, `struct net_bridge_port`, `struct net_bridge_vlan`, `struct net_bridge_vlan_group`, `struct net_bridge_fdb_entry`, `struct net_bridge_mdb_entry`, `struct net_bridge_port_group`, `struct net_bridge_mcast`, `struct net_bridge_mcast_port`, and `struct br_input_skb_cb`. `struct net_bridge` owns bridge-wide locks, device pointer, option bits, VLAN group, FDB tables, port list, STP state/timers, multicast context, sysfs object, switchdev hardware-domain tracking, and optional MRP/CFM lists. `struct net_bridge_port` binds a netdevice to a bridge and stores port flags, VLAN group, backup port, STP state, timers, multicast context, sysfs name, switchdev identity, and STP extended stats.

Inline APIs include bridge-port lookup helpers for RCU and RTNL contexts, option helpers such as `br_opt_get()`, VLAN validity/range helpers, VLAN group dereference helpers, multicast router/querier helpers, and switchdev stubs when offload support is disabled. The file also declares a broad internal API surface for `br_device.c`, `br_fdb.c`, `br_forward.c`, `br_if.c`, `br_input.c`, `br_multicast.c`, `br_vlan.c`, `br_mst.c`, netfilter, STP, netlink, sysfs, switchdev, MRP, CFM, and ARP/ND proxy suppression.

## Control Flow

As a header, control flow is expressed through shared state and inline gating. Packet ingress stores bridge-specific metadata in `BR_INPUT_SKB_CB()`, which later forwarding, multicast, switchdev, VLAN, and netfilter paths read. Device membership sets `dev->rx_handler_data` to a `net_bridge_port`, then lookup helpers enforce the expected RCU or RTNL access mode. VLAN helpers distinguish global master entries from per-port entries and context-only bridge VLANs. Option bits in `net_bridge.options` drive conditional behavior across bridge modules without separate global state.

Conditional compilation is also a major flow mechanism. When features such as VLAN filtering, multicast snooping, MST, bridge netfilter, sysfs, or switchdev are disabled, this header supplies no-op or `-EOPNOTSUPP` inline replacements so callers can compile with simple call sites.

## Dependencies

The header depends on Linux netdevice, if_bridge UAPI, netpoll, u64 stats, route, IPv6 fib, packet classifier, VLAN, rhashtable, and refcount infrastructure. It also relies on UAPI definitions for bridge flags, STP states, MDB router types, and boolean options. Many declarations depend on configuration symbols, especially `CONFIG_BRIDGE_VLAN_FILTERING`, `CONFIG_BRIDGE_IGMP_SNOOPING`, `CONFIG_NET_SWITCHDEV`, `CONFIG_BRIDGE_NETFILTER`, `CONFIG_SYSFS`, `CONFIG_BRIDGE_MRP`, and `CONFIG_BRIDGE_CFM`.

## Integration Points

Every listed implementation file in this work item includes `br_private.h` directly or through a companion private header. It is the shared ABI inside `net/bridge`, not a public userspace ABI. It integrates with external kernel subsystems by carrying `struct net_device`, `struct sk_buff`, `struct rhashtable`, `struct timer_list`, `struct delayed_work`, `struct kobject`, switchdev notifier data, netfilter fake route state, and per-CPU stats objects.

## Risks

Because it is the bridge-wide private contract, small layout or semantic changes have broad blast radius. Locking annotations are implicit in many comments and helper names; using an RCU helper under RTNL assumptions, or vice versa, can create races. Feature stubs can hide missing functionality at build time, so callers must handle `-EOPNOTSUPP` and no-op behavior. The packet control block shares `skb->cb`, so bridge paths must preserve assumptions about ownership and field initialization.

## Test/Build Signals

Build signals are strongest across a configuration matrix: bridge with and without VLAN filtering, multicast snooping, IPv6, netfilter, sysfs, switchdev, MRP, CFM, MST, netpoll, and TC skb extensions. Runtime signals include basic bridge creation, port enslave/delete, forwarding, VLAN filtering, multicast MDB changes, STP transitions, switchdev offload attach/detach, and sysfs/netlink attribute operations. Static analysis should pay attention to RCU dereference context, timer lifetime, and feature-stub return handling.


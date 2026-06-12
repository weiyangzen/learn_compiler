# Research: sources/linux/net/core/rtnetlink.c

## Purpose

`rtnetlink.c` implements the protocol-independent core of the route netlink (`NETLINK_ROUTE`) control plane. It owns the global RTNL lock helpers, per-network-namespace rtnetlink sockets, registration and dispatch of `RTM_*` message handlers, link-type and address-family extension registries, and the common implementations for link, FDB, bridge, statistics, and MDB netlink operations.

## Important APIs and Data Structures

- RTNL locking APIs include `rtnl_lock()`, `rtnl_unlock()`, `__rtnl_unlock()`, `rtnl_trylock()`, `rtnl_is_locked()`, `refcount_dec_and_rtnl_lock()`, optional per-net RTNL helpers under `CONFIG_DEBUG_NET_SMALL_RTNL`, and deferred `rtnl_kfree_skbs()`.
- Message dispatch is represented by `struct rtnl_link` entries in `rtnl_msg_handlers[RTNL_FAMILY_MAX + 1]`. `__rtnl_register_many()`, `__rtnl_unregister_many()`, and `rtnl_unregister_all()` update these RCU-published handler tables.
- Link-kind integration uses `struct rtnl_link_ops` objects registered through `rtnl_link_register()` and `rtnl_link_unregister()`. These provide callbacks for allocation, creation, deletion, validation, link data filling, link changes, slave data, and per-kind extended stats.
- Address-family extensions use `struct rtnl_af_ops`, `rtnl_af_register()`, and `rtnl_af_unregister()` for AF-specific link attributes, validation, setting, and stats filling.
- Netlink attribute policies include `ifla_policy`, `ifla_info_policy`, `ifla_vf_policy`, `ifla_port_policy`, `ifla_xdp_policy`, bridge/FDB/MDB policies, and stats get/set policies.
- Exported helpers include `rtnetlink_send()`, `rtnl_unicast()`, `rtnl_notify()`, `rtnl_set_sk_err()`, `rtnetlink_put_metrics()`, `rtnl_put_cacheinfo()`, `netif_set_operstate()`, `rtnl_get_net_ns_capable()`, `rtnl_nla_parse_ifinfomsg()`, `rtnl_link_get_net()`, `rtnl_delete_link()`, `rtnl_configure_link()`, `rtnl_create_link()`, `rtmsg_ifinfo_build_skb()`, `rtmsg_ifinfo_send()`, `rtmsg_ifinfo()`, `rtmsg_ifinfo_newnet()`, default FDB/bridge helpers, and `rtnl_offload_xstats_notify()`.

## Control Flow

Initialization starts in `rtnetlink_init()`: it registers per-net operations, the netdevice notifier, and the built-in handler table. Each network namespace gets a `NETLINK_ROUTE` socket from `rtnetlink_net_init()`, configured to call `rtnetlink_rcv()`.

Inbound netlink messages pass through `netlink_rcv_skb()` into `rtnetlink_rcv_msg()`. The dispatcher validates the `RTM_*` type, extracts the request family, enforces `CAP_NET_ADMIN` for non-GET operations, looks up a family-specific or `PF_UNSPEC` handler, takes a module reference, and either starts a dump with `rtnetlink_dump_start()` or invokes the handler. Locked handlers run under RTNL; handlers marked unlocked bypass the global lock. Dump handlers may be wrapped by `rtnl_dumpit()` to take RTNL per dump iteration or to preserve split `NLM_DONE` behavior.

Link dumps and notifications build messages through `rtnl_fill_ifinfo()`. That function writes the `ifinfomsg`, base device attributes, queue and size limits, master, carrier, stats, VF info, port metadata, XDP state, link-kind data, AF-specific nested data, alternate names, devlink/DPLL parent data, and namespace identifiers. `rtnl_dump_ifinfo()` walks devices with optional target-netns, master, kind, and extension-mask filters. `rtnl_getlink()` emits one link. Netdevice notifier events map to `IFLA_EVENT_*` and call `rtmsg_ifinfo_event()`.

Link mutation flows through `rtnl_setlink()` and `rtnl_newlink()`. They parse `IFLA_*` attributes, resolve target/link/peer namespaces, lock all involved namespaces with `struct rtnl_nets`, look up or create devices, validate attributes, and call `do_setlink()`. `do_setlink()` commits namespace moves, map changes, MAC/MTU/group/name/alias/broadcast/flag/master/carrier/queue/GSO/GRO/VF/port/AF/protodown/XDP changes and notifies when state changes. New devices use `rtnl_create_link()` and `rtnl_newlink_create()` to allocate, initialize, register, configure flags, and attach masters. Deletion uses `rtnl_dellink()`, `rtnl_delete_link()`, and optional group delete.

FDB, bridge, stats, and MDB handlers are registered for `PF_BRIDGE` or generic stats message types. FDB add/delete/get/dump parse `ndmsg`/`NDA_*`, route operations to bridge masters or device `ndo_fdb_*` callbacks, and fall back to local unicast/multicast address list helpers for simple devices. Bridge link get/set/delete routes `IFLA_AF_SPEC` bridge attributes to master or self callbacks and emits link notifications. Stats get/dump/set parse `if_stats_msg` masks, fill link stats, link-kind xstats, slave xstats, offload xstats, and AF stats, and can enable or disable L3 offload stats. MDB get/add/delete/dump validate bridge multicast entries and call device `ndo_mdb_*` callbacks, including bulk deletion.

## Dependencies

This file depends on netlink core helpers, SKB allocation and attribute writers, `struct net_device`, netdevice lists and notifiers, per-net namespace infrastructure, module references, RCU/SRCU, rtnetlink UAPI constants, bridge/VLAN headers, XDP/BPF hooks, devlink and DPLL helpers, qdisc access, lockdep, capability checks, and many `net_device_ops` callbacks. Optional behavior is controlled by configuration such as IPv6, RPS, bridge-related operation availability, BPF/XDP support, and small RTNL debug locking.

## Integration Points

The file is the central integration point between userspace tools such as `ip link`, `bridge`, and stats consumers and kernel device drivers. Device drivers and virtual link modules plug into it through `rtnl_link_ops`, `rtnl_af_ops`, and `net_device_ops` callbacks. Network namespaces integrate through per-net rtnetlink sockets, target namespace attributes, and multi-net locking. Netdevice lifecycle code integrates through RTNL locking and notifier-driven link messages. Bridge, VLAN, devlink, DPLL, XDP, AF-specific stacks, and offload stats all publish data or accept configuration through the netlink messages assembled here.

## Risks

RTNL locking and per-net namespace ordering are high-risk areas; incorrect ordering can deadlock against unregister paths or cross-namespace link creation. Many operations commit changes incrementally, and `do_setlink()` explicitly warns when a later error leaves partial configuration applied. Attribute size calculations must match fill functions or dumps can hit `-EMSGSIZE` and warnings. RCU/SRCU handler publication must preserve module lifetime and avoid use-after-free. Strict-vs-legacy parsing preserves old userspace behavior, so tightening validation can break compatibility. FDB/MDB bulk delete and bridge self/master flag handling depend on drivers clearing or honoring flags consistently.

## Test and Build Signals

Build signals include successful compilation with and without IPv6, RPS, BPF/XDP-capable drivers, bridge-capable drivers, devlink/DPLL users, lockdep, and `CONFIG_DEBUG_NET_SMALL_RTNL`. Runtime signals include `ip link add/set/del/get`, cross-netns link moves, dump filtering by kind/master/netns, link notifications on netdevice events, XDP attach/replace, VF configuration, bridge FDB/MDB add/delete/get/dump including bulk delete, stats get/dump/set with offload masks, and lockdep/KASAN/KCSAN-clean unregister and module unload paths.

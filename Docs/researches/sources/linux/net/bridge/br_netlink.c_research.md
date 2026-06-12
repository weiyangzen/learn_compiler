# Research: sources/linux/net/bridge/br_netlink.c

## Purpose

`br_netlink.c` is the rtnetlink control surface for Linux bridge devices and bridge ports. It registers the `bridge` link kind, validates and applies bridge-wide attributes, applies per-port bridge attributes, encodes bridge/port state into `RTM_NEWLINK` replies and notifications, and routes nested `IFLA_AF_SPEC` bridge payloads to VLAN, VLAN tunnel, MRP, CFM, and MST handlers. It is the main bridge integration point for `ip link`, `bridge link`, and other rtnetlink consumers.

## Important APIs/Data Structures

Key exported APIs are `br_netlink_init()`, `br_netlink_fini()`, `br_getlink()`, `br_setlink()`, `br_dellink()`, `br_ifinfo_notify()`, `br_info_notify()`, and `br_process_vlan_info()`. The file defines `br_link_ops`, the `struct rtnl_link_ops` for `kind = "bridge"`, with bridge setup, validation, create/change/delete callbacks, dump sizing, info fill, extended stats, and slave-port policy callbacks.

Important local helpers include `br_fill_ifinfo()` for per-device link messages, `br_port_fill_attrs()` for `IFLA_PROTINFO`, `br_changelink()` for bridge attributes, `br_setport()` for port attributes, `br_afspec()` for nested protocol-specific payloads, and VLAN range helpers such as `br_fill_ifvlaninfo_compressed()` and `br_vlan_info()`. Attribute validation is driven by `br_policy[]` and `br_port_policy[]`.

## Control Flow

Initialization calls `br_vlan_rtnl_init()`, registers bridge AF operations with `rtnl_af_register()`, then registers `br_link_ops`. Creation flows through `br_dev_newlink()`: register the netdevice, optionally apply a supplied MAC as bridge ID, then call `br_changelink()` for initial attributes. Bridge attribute changes in `br_changelink()` are a long ordered dispatch: STP timers, ageing time, STP mode/state, priority, VLAN filtering/protocol/default PVID/stats, group forwarding, group address, FDB flush, multicast controls, bridge netfilter booleans, multi-bool options, and FDB learned limits.

Port changes enter through `br_setlink()` or the slave callback `br_port_slave_changelink()`. `br_setlink()` accepts legacy binary `IFLA_PROTINFO` state updates or nested port attributes, protects port mutations with `br->lock`, then processes `IFLA_AF_SPEC` if present. `br_afspec()` iterates nested attributes and hands each to VLAN, VLAN tunnel, MRP, CFM, or MST code. If state changed, it emits `RTM_NEWLINK` notifications.

Dumping and notification allocate a netlink skb sized by `br_nlmsg_size()` and fill it through `br_fill_ifinfo()`. Optional filters decide whether VLANs, compressed VLAN ranges, MRP, CFM config/status, and MST state are included. Extended stats are paginated through `br_fill_linkxstats()` using `prividx` to continue VLAN-stat dumps when skb space is exhausted.

## Dependencies

This file depends on rtnetlink core, net namespace/device APIs, `uapi/linux/if_bridge.h`, and bridge internals from `br_private.h`, `br_private_stp.h`, `br_private_cfm.h`, `br_private_tunnel.h`, and `br_private_mcast_eht.h`. It calls into VLAN, multicast, STP, FDB, MRP, CFM, MST, switchdev, and netfilter-option helpers declared in `br_private.h`. Several behaviors are gated by `CONFIG_BRIDGE_VLAN_FILTERING`, `CONFIG_BRIDGE_IGMP_SNOOPING`, `CONFIG_IPV6`, and `CONFIG_BRIDGE_NETFILTER`.

## Integration Points

The primary external integration is rtnetlink: `br_link_ops` exposes bridge devices as a netlink link type, while `br_af_ops` supplies AF_BRIDGE sizing. Notifications use `rtnl_notify()` on `RTNLGRP_LINK`. Port flag changes integrate with switchdev via `br_switchdev_set_port_flag()` before committing flags. VLAN operations notify listeners with `br_vlan_notify()`. CFM, MRP, and MST are reached only through nested bridge AF attributes, so this file is their common userspace control entry.

## Risks

The largest risk is attribute size/accounting drift: `br_nlmsg_size()`, `br_get_size()`, and `br_get_link_af_size_filtered()` must stay aligned with fill functions or dumps can return `-EMSGSIZE`. The file mixes RTNL, RCU, and `br->lock`; callers must preserve expected locking around VLAN groups, port flags, timers, and STP fields. Port MAB validation is order-sensitive because enabling MAB requires both locked and learning flags. Range parsing for VLANs and tunnels must reject malformed begin/end sequences or it can produce partial changes and confusing notifications.

## Test/Build Signals

Compile coverage should include bridge as built-in or module with VLAN filtering, multicast snooping, bridge netfilter, MRP, CFM, MST, and switchdev permutations. Runtime signals include `ip link add type bridge`, `ip link set type bridge ...`, `bridge vlan add/del/show`, compressed VLAN dumps, `bridge -d link show`, link xstats dumps, and notification listeners observing `RTM_NEWLINK`/`RTM_NEWVLAN`/`RTM_DELVLAN`. Error-path tests should cover invalid MAC addresses, invalid VLAN ranges, STP mode changes while STP is enabled, MAB without locked learning, missing backup ports, and insufficient skb sizing.


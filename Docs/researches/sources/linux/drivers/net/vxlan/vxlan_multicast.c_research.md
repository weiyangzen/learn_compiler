# Research: sources/linux/drivers/net/vxlan/vxlan_multicast.c

## Purpose

`vxlan_multicast.c` owns multicast group membership management for VXLAN sockets. It joins or leaves IPv4 IGMP and IPv6 multicast memberships for the device default remote group and, when VNI filtering is enabled, for per-VNI remote groups. It also detects whether a group is still used by another VXLAN device sharing the same underlying socket before leaving.

## Important APIs/Data Structures

The public functions are `vxlan_igmp_join()`, `vxlan_igmp_leave()`, `vxlan_group_used()`, `vxlan_multicast_join()`, and `vxlan_multicast_leave()`. The file works with `struct vxlan_dev`, `struct vxlan_net`, `struct vxlan_sock`, `struct vxlan_vni_group`, `struct vxlan_vni_node`, and `union vxlan_addr`.

`vxlan_group_used_match()` performs the basic multicast-address, address-equality, and ifindex match check. `vxlan_group_used_by_vnifilter()` extends this across a VXLAN device's VNI list. `vxlan_multicast_join_vnigrp()` and `vxlan_multicast_leave_vnigrp()` handle per-VNI groups.

## Control Flow

`vxlan_multicast_join()` first joins the device default remote group if it is multicast, treating `-EADDRINUSE` as success. If the device has `VXLAN_F_VNIFILTER`, it then walks the VNI group and joins each per-VNI multicast remote group that differs from the default group. On failure during a VNI-group join, it unwinds groups joined earlier in the loop.

`vxlan_multicast_leave()` checks whether the default multicast group is still used by another running VXLAN device on the same socket. If not, it leaves that group. In VNI-filter mode it then walks per-VNI groups and leaves only groups no other VXLAN device still uses.

`vxlan_igmp_join()` and `vxlan_igmp_leave()` choose the remote address and outgoing ifindex from explicit parameters or the device default destination. IPv4 uses `ip_mc_join_group()` / `ip_mc_leave_group()` under the socket lock. IPv6, when built, uses `ipv6_sock_mc_join()` / `ipv6_sock_mc_drop()` under the IPv6 socket lock.

`vxlan_group_used()` avoids unnecessary namespace scans when the relevant shared socket refcount is one. Otherwise it iterates the namespace VXLAN device list, skips non-running devices and the device being left, restricts matches to devices sharing the same IPv4 or IPv6 socket, and checks either the default group or the VNI-filter group's per-VNI addresses.

## Dependencies

This file depends on kernel multicast membership APIs, socket locking, network namespaces, and VXLAN shared helpers from `vxlan_private.h`. It assumes callers hold the appropriate RTNL/device lifecycle context because it uses `rtnl_dereference()` on sockets and VNI groups and walks the VXLAN namespace list.

## Integration Points

`vxlan_core.c` calls `vxlan_multicast_join()` during device open after sockets are attached, and calls `vxlan_multicast_leave()` during device stop before releasing sockets. `vxlan_vnifilter.c` calls `vxlan_igmp_join()`, `vxlan_igmp_leave()`, and `vxlan_group_used()` when per-VNI remote groups are added, changed, or deleted while a device is up. The group-use check is also important for socket sharing: multiple VXLAN devices can share a UDP socket and multicast group, so one device stopping must not leave a group still needed by another device.

## Risks

Group leave correctness depends on matching the same address family, socket, multicast address, and ifindex. A missed VNI-filter group can drop multicast traffic for a still-active VNI; an overly conservative match can leak group membership. IPv6 support is conditional, so non-IPv6 builds return `-EINVAL` for non-IPv4 join/leave paths. The VNI-group join unwind code must preserve partial-join rollback order and avoid leaving the default group or unrelated duplicate groups. The helper assumes sockets exist when join/leave is called; lifecycle ordering in `vxlan_core.c` is therefore important.

## Test/Build Signals

Build coverage should include IPv4-only and IPv6-enabled configurations. Runtime tests should create VXLAN devices with multicast remotes, open/close them, verify IGMP/MLD membership behavior, share the same group across multiple VXLAN devices, and confirm that stopping one device does not leave a group used by another. VNI-filter tests should add per-VNI multicast groups, update them while the device is up, validate default-group deduplication, and verify cleanup on partial join failure and device shutdown.

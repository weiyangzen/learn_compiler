# Research: sources/linux/net/phonet/pn_netlink.c

## Purpose

`pn_netlink.c` implements rtnetlink control and notifications for Phonet addresses and routes. It lets privileged userspace add/delete/dump Phonet interface addresses and route table entries.

## Important APIs and Data Structures

Address helpers are `phonet_address_notify()`, `addr_doit()`, `fill_addr()`, and `getaddr_dumpit()`. Route helpers are `rtm_phonet_notify()`, `route_doit()`, `fill_route()`, and `route_dumpit()`. `phonet_rtnl_msg_handlers[]` registers handlers for `RTM_NEWADDR`, `RTM_DELADDR`, `RTM_GETADDR`, `RTM_NEWROUTE`, `RTM_DELROUTE`, and `RTM_GETROUTE` under `PF_PHONET`.

## Control Flow

`phonet_netlink_register()` registers all rtnetlink handlers. Address mutations parse an `ifaddrmsg` and `IFA_LOCAL`, require `CAP_NET_ADMIN` and `CAP_SYS_ADMIN`, validate that the low two address bits are clear, look up the target device under RCU, call `phonet_address_add()` or `phonet_address_del()`, and multicast a notification on success. Address dumps iterate the per-net Phonet device list and bitmap state. Route mutations parse `rtmsg`, `RTA_DST`, and `RTA_OIF`, validate main-table unicast routes and aligned addresses, modify the Phonet route table, synchronize RCU/drop device refs after successful deletes, and notify listeners. Route dumps walk the 64 route slots.

## Dependencies

The file depends on rtnetlink, netlink attribute parsing, Phonet device/route APIs from `pn_dev.c`, namespace selection through the request socket, RCU, and Phonet multicast groups `RTNLGRP_PHONET_IFADDR` and `RTNLGRP_PHONET_ROUTE`.

## Integration Points

This is the userspace management plane for the Phonet forwarding state consumed by `af_phonet.c` and `pn_dev.c`. Notifications keep route/address monitoring tools synchronized.

## Risks

Capability checks are intentionally strict and should not be weakened. Dump continuation uses `cb->args` and must avoid skipping or repeating entries under concurrent updates. Route deletion lifetime depends on the `phonet_route_del()` contract. The snapshot contains a duplicated `rtnl_notify()` call in `rtm_phonet_notify()`, which would multicast the same route event twice and should be treated as a behavioral risk if present in builds.

## Test and Build Signals

Tests should add/delete/dump Phonet addresses and routes, validate rejection of unaligned addresses and invalid route tables/types, check permissions, monitor multicast notifications, and delete routes while lookups are active. Build should verify handler signatures match current rtnetlink APIs.

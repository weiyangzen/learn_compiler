# Research: sources/linux/include/net/addrconf.h

## Purpose
This header defines IPv6 address-configuration, multicast, anycast, address-label, notifier, and inet6 device/address lifetime helpers. It is the shared interface for IPv6 autoconfiguration, Duplicate Address Detection support, prefix handling, source address selection, multicast membership, and netdevice IPv6 state access.

## Important APIs and Data Structures
Constants define router solicitation timing, temporary-address lifetimes, address limits, timer fuzz, and infinite lifetime. `struct prefix_info` models RFC4861 prefix information options and is size-checked at 32 bytes. `struct ifa6_config`, `in6_validator_info`, and `inet6_fill_args` carry address add/fill/validation parameters. APIs include `addrconf_init/cleanup`, address add/delete/set-destination, `ipv6_chk_addr*`, source address selection, link-local address creation, prefix receive/add helpers, address-label init/query, multicast and anycast join/drop/device operations, notifier registration, netconf notification, inet6 device ref helpers, and multicast address classifiers.

## Control Flow
IPv6 init registers address configuration subsystems. Netdevice and router-advertisement paths create link-local addresses, receive prefix options, validate lifetimes, add addresses, join solicited-node multicast groups, and notify listeners. Socket paths join/drop multicast or anycast groups. Callers access `inet6_dev` under RCU/RTNL or take references with `in6_dev_get()` and release with `in6_dev_put()`.

## Dependencies
The header depends on IPv6 core types, netdevices, `if_inet6`, skb helpers, RCU/RTNL accessors, refcounting, ICMPv6 constants, and optional procfs/Mobile IPv6 configuration.

## Integration Points
It integrates IPv6 netdevice state with routing, neighbor discovery, multicast listener discovery, netlink notifications, address validators, socket multicast/anycast APIs, and proc/net reporting.

## Risks
Accessors have different locking/refcount requirements; using `__in6_dev_get()` without RCU or RTNL is unsafe. Lifetime conversions guard overflow and must preserve infinite lifetime semantics. Prefix and multicast parsing must validate skb lengths. Refcount helpers must be balanced for `inet6_dev` and `inet6_ifaddr`.

## Test and Build Signals
Build coverage requires IPv6 plus optional procfs and MIPv6 paths. Runtime signals include SLAAC prefix processing, link-local generation for Ethernet and device-id cases, DAD failure handling, multicast/anycast join-drop correctness, notifier delivery, safe device teardown, source address selection, and MLD packet detection on short skbs.

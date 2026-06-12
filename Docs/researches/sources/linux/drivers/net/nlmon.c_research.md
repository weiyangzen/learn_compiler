# Research: sources/linux/drivers/net/nlmon.c

## Purpose
This file implements the `nlmon` rtnl link type, a virtual netdevice that taps netlink traffic for packet capture and monitoring.

## Important APIs/Data Structures
The key private structure is `struct nlmon`, which embeds `struct netlink_tap`. `nlmon_link_ops` registers the `nlmon` kind. `nlmon_ops` implements open, stop, transmit, and stats callbacks, and `nlmon_ethtool_ops` reports link always on.

## Control Flow
Creating an nlmon device uses `nlmon_setup` to set ARPHRD_NETLINK type, no-queue flags, MTU bounds, features, stats type, and ops. Opening initializes the embedded tap with the netdev and module pointer and registers it through `netlink_add_tap`. Closing removes the tap. TX only accounts the skb length and frees it. Stats read per-CPU lightweight RX counters.

## Dependencies
The file depends on rtnl link registration, netlink tap APIs, netdevice setup/stat helpers, ethtool link reporting, and module lifecycle macros.

## Integration Points
Userspace creates devices with `ip link add type nlmon` and captures netlink traffic through normal packet capture paths. The netlink subsystem delivers tapped packets to the netdevice while it is open.

## Risks
The validate callback rejects user-supplied hardware addresses. MTU is a soft netlink-message-size expectation rather than a physical device MTU. Open/close must balance tap registration with module references.

## Test/Build Signals
Tests should create and delete an nlmon link, bring it up/down, observe netlink packets with a capture tool, verify stats increase, confirm ethtool link reports up, and check that address attributes are rejected.

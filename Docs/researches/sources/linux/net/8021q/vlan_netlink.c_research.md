# Research: sources/linux/net/8021q/vlan_netlink.c

## Purpose
This file implements the rtnetlink `kind = "vlan"` interface for creating, changing, deleting, and dumping VLAN devices.

## Important APIs/data structures
- `vlan_policy` and `vlan_map_policy` validate VLAN netlink attributes.
- `vlan_validate()` checks link address, protocol, VID range, flags, and nested QoS maps.
- `vlan_newlink()` initializes `struct vlan_dev_priv` and registers the VLAN device.
- `vlan_changelink()` updates flags and ingress/egress QoS maps.
- `vlan_fill_info()` serializes VLAN attributes for dumps.
- `vlan_link_ops` registers the rtnl link operations.

## Control flow
Netlink validation runs before creation/change. Newlink requires `IFLA_VLAN_ID` and `IFLA_LINK`, resolves the lower device in the link namespace, defaults protocol to 802.1Q, initializes private VLAN fields and reorder flag, validates the real device, chooses a default MTU bounded by lower-device constraints, applies initial flags/QoS maps, and calls `register_vlan_dev()`. Change operations apply flags and nested QoS mappings. Dump operations emit protocol, ID, flags, and present ingress/egress maps.

## Dependencies
The file depends on rtnetlink, netlink attribute helpers, netdevice lookup, VLAN private helpers from `vlan.h`, and the registration logic in `vlan.c`.

## Integration points
Userspace `ip link add link DEV name NAME type vlan id VID` reaches this file. `vlan.c` registers/unregisters `vlan_link_ops` at module init/exit.

## Risks
Initial `vlan_changelink()` can allocate egress mappings before registration; failure must free them, and this file does so. MTU validation must account for lower devices that reduce VLAN MTU. Netlink extack messages are important for diagnosing invalid protocol, flags, ID, or missing link.

## Test/build signals
Runtime tests should cover creation with default and explicit protocols, invalid IDs, bad MAC addresses, flag masks, QoS map add/remove, dump output, delete through rtnl, and namespace lower-link resolution.

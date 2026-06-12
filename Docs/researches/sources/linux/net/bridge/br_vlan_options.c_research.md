# Research: sources/linux/net/bridge/br_vlan_options.c

## Purpose
This file implements per-VLAN and global VLAN option processing for the bridge VLAN database. It serializes options into rtnetlink dumps, applies state/tunnel/multicast/neighbour-suppression/MST settings, and emits VLAN option notifications.

## Important APIs/data structures
Important APIs include `br_vlan_opts_eq_range()`, `br_vlan_opts_fill()`, `br_vlan_opts_nl_size()`, `br_vlan_process_options()`, `br_vlan_global_opts_can_enter_range()`, `br_vlan_global_opts_fill()`, and `br_vlan_rtm_process_global_options()`. It uses `struct net_bridge_vlan`, `struct net_bridge_vlan_group`, `struct br_mcast_ctx`, per-port multicast contexts, and nested netlink attribute policies for `BRIDGE_VLANDB_ENTRY_*`, `BRIDGE_VLANDB_TINFO_*`, and `BRIDGE_VLANDB_GOPTS_*`.

## Control flow
Dump paths compare adjacent VLANs to decide whether they can be coalesced into a range, then emit state, tunnel ID, neighbour suppression, multicast router/group data, global multicast parameters, and MSTI. Set paths parse nested attributes, validate whether the request targets a bridge or port VLAN, modify each VLAN in the requested range, collect contiguous changed ranges, and notify either regular VLAN entries or global options. Per-VLAN state changes are rejected under kernel STP or MST because those subsystems own state.

## Dependencies
The file depends on bridge private helpers, rtnetlink attribute parsing, tunnel helpers through `br_vlan_tunnel_info()`, multicast snooping helpers under `CONFIG_BRIDGE_IGMP_SNOOPING`, IPv6 MLD options under `CONFIG_IPV6`, and MST helpers for `BRIDGE_VLANDB_GOPTS_MSTI`.

## Integration points
It is called from `br_vlan.c` rtnetlink processing after VLAN entries are created or located. It integrates with per-port tunnel mappings, multicast VLAN snooping state, neighbour suppression behavior, MST configuration, and VLAN database notifications consumed by userspace tools such as `bridge vlan`.

## Risks
Range option changes can partially apply before a later VLAN in the range fails validation. Port-only options such as tunnel mapping, neighbour suppression, and per-port multicast group limits must not be accepted on bridge-global VLANs. State changes must stay synchronized with cached PVID state. Conditional multicast attributes make dump size and validation dependent on kernel configuration.

## Test/build signals
Build signals include configurations with and without bridge IGMP snooping, IPv6, and MST support. Runtime checks should cover `bridge vlan set` for state, tunnel info, neighbour suppression, multicast router/max-groups, global multicast options, MSTI, range notifications, and expected `extack` failures for non-port or missing VLAN targets.

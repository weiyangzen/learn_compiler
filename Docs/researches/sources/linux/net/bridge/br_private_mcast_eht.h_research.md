# Research: sources/linux/net/bridge/br_private_mcast_eht.h

## Purpose

`br_private_mcast_eht.h` defines bridge multicast Explicit Host Tracking data structures and helpers. EHT tracks multicast hosts and their source-filter state per bridge port group, enabling more precise IGMPv3/MLDv2 source filtering decisions and fast-leave behavior.

## Important APIs/Data Structures

The main data structures are `union net_bridge_eht_addr`, `struct net_bridge_group_eht_host`, `struct net_bridge_group_eht_set_entry`, and `struct net_bridge_group_eht_set`. Hosts are organized in red-black trees by address, and each host keeps a list of source-set entries plus a filter mode. Per-source sets also use red-black trees and timers. `BR_MCAST_DEFAULT_EHT_HOSTS_LIMIT` defines the default per-port tracked-host limit.

When multicast snooping is enabled, the header declares `br_multicast_eht_clean_sets()`, `br_multicast_eht_handle()`, and `br_multicast_eht_set_hosts_limit()`. Inline helpers test whether a port group should be deleted after fast leave, whether host count is over the limit, and increment/decrement per-port EHT host counters.

## Control Flow

This header does not implement the packet algorithm, but the expected flow is visible from the types. IGMP/MLD reports are handled by `br_multicast_eht_handle()`, which receives multicast context, port group, host address, source list, address size, and record type. It updates host and source-set trees and arms timers through entries that carry `struct timer_list` and multicast GC objects. Cleanup tears down all EHT sets for a port group. Fast leave can delete a port group only when the port has `BR_MULTICAST_FAST_LEAVE` and no tracked EHT hosts remain.

## Dependencies

The header depends on bridge multicast types from `br_private.h`, red-black tree nodes, hlist nodes, timers, IPv4 and optional IPv6 address storage, and `CONFIG_BRIDGE_IGMP_SNOOPING`. Without multicast snooping, only the structural definitions remain visible; the function declarations and inline host-counter helpers are not compiled.

## Integration Points

`struct net_bridge_port_group` in `br_private.h` contains `eht_set_tree` and `eht_host_tree`, which are populated using these types. Per-port limits and current counts live in `struct net_bridge_port` and are exposed by netlink through `br_netlink.c` as `IFLA_BRPORT_MCAST_EHT_HOSTS_LIMIT` and `IFLA_BRPORT_MCAST_EHT_HOSTS_CNT`. The limit setter is used by both netlink and, indirectly, management tools.

## Risks

EHT state is tree-heavy and timer-heavy, so teardown ordering matters. Host counters must stay balanced with insert/delete paths or limit enforcement becomes wrong. IPv4/IPv6 address-size handling must match the protocol of the report being processed. Fast-leave deletion relies on `RB_EMPTY_ROOT(&pg->eht_host_tree)`, so stale host nodes could prevent cleanup, while premature deletion could drop active receivers.

## Test/Build Signals

Build coverage requires `CONFIG_BRIDGE_IGMP_SNOOPING`, with and without IPv6. Runtime signals include IGMPv3 and MLDv2 reports with include/exclude source lists, host-limit enforcement, timer expiry of source entries, fast leave with and without remaining hosts, and netlink get/set of EHT host limits. Stress tests should churn many hosts and sources to expose counter, tree, and GC lifetime bugs.


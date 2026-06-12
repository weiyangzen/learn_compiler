# Research: sources/linux/net/bridge/netfilter/Kconfig

## Purpose
This file defines configuration symbols for bridge netfilter support. It gates nf_tables bridge expressions, native bridge connection tracking, and legacy ebtables tables, matches, targets, and watchers.

## Important APIs/data structures
The main menu symbols are `NF_TABLES_BRIDGE`, `NF_CONNTRACK_BRIDGE`, `BRIDGE_NF_EBTABLES_LEGACY`, and `BRIDGE_NF_EBTABLES`. Feature symbols include `NFT_BRIDGE_META`, `NFT_BRIDGE_REJECT`, `BRIDGE_EBT_BROUTE`, `BRIDGE_EBT_T_FILTER`, `BRIDGE_EBT_T_NAT`, ebtables match symbols such as `BRIDGE_EBT_IP` and `BRIDGE_EBT_VLAN`, target symbols such as `BRIDGE_EBT_DNAT`, and watcher symbols such as `BRIDGE_EBT_LOG`.

## Control flow
Kconfig visibility starts with high-level menus. nf_tables bridge options are visible only under `NF_TABLES_BRIDGE`. Legacy ebtables table, match, target, and watcher options are visible only under `BRIDGE_NF_EBTABLES`, with table support depending additionally on `BRIDGE_NF_EBTABLES_LEGACY`. Individual symbols add protocol dependencies, such as IPv6 for `BRIDGE_EBT_IP6` and INET for `BRIDGE_EBT_ARPREPLY`.

## Dependencies
The file depends on bridge, netfilter, xtables, nf_tables, conntrack, reject, IPv4/IPv6 reject helpers, and selected bridge netfilter family support via `NETFILTER_FAMILY_BRIDGE`.

## Integration points
The symbols are consumed by the adjacent Makefile to compile bridge netfilter objects. They also control module availability for userspace ebtables and nftables commands.

## Risks
Incorrect dependencies can expose objects without their protocol helpers, such as reject helpers or IPv6 parsing support. Legacy and nftables bridge paths coexist, so symbol names must preserve compatibility expectations for old ebtables users and newer nftables users.

## Test/build signals
Build signals include `allmodconfig`, bridge-only netfilter configs, nftables bridge-only configs, and legacy ebtables configs. Kconfig UI checks should verify that table modules are hidden without legacy ebtables core and that protocol-specific modules follow their IPv4/IPv6/INET dependencies.

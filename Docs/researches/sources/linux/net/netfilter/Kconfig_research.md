# Research: sources/linux/net/netfilter/Kconfig

## Purpose
This Kconfig file defines the core Netfilter configuration menu for the Linux networking stack. It exposes ingress/egress hook support, nfnetlink services, connection tracking, NAT, nf_tables, flow tables, Xtables matches and targets, and then includes the ipset and IPVS submenus.

## Important APIs/Data Structures
- `menu "Core Netfilter Configuration"` gates the options on `INET && NETFILTER`.
- Core symbols include `NETFILTER_INGRESS`, `NETFILTER_EGRESS`, `NETFILTER_NETLINK`, `NF_CONNTRACK`, `NF_NAT`, `NF_TABLES`, `NETFILTER_XTABLES`, and `NETFILTER_XT_SET`.
- `source "net/netfilter/ipset/Kconfig"` integrates the ipset type menu used by the listed ipset sources.
- Kconfig relationships encode dependencies and selects such as `NF_CONNTRACK` selecting IPv4/IPv6 defrag support, nf_tables selecting `NETFILTER_NETLINK`, and `NETFILTER_XT_SET` depending on `IP_SET`.

## Control Flow
The file is declarative. Configuration traversal starts in the core menu, conditionally enters `if NF_CONNTRACK`, `if NF_TABLES`, `if NF_TABLES_NETDEV`, and `if NETFILTER_XTABLES`, then sources ipset and IPVS Kconfig files after the core menu. User selections determine which Makefile objects are built by matching `CONFIG_*` symbols.

## Dependencies
Most features depend on `NETFILTER_ADVANCED`, protocol families, or subsystem prerequisites. Connection tracking gates NAT and many matches, nf_tables gates nft expressions and flow table support, and Xtables gates legacy iptables matches/targets. The ipset submenu depends on its own `IP_SET` menuconfig in the sourced file.

## Integration Points
The symbols defined here feed `sources/linux/net/netfilter/Makefile`. `NETFILTER_XT_SET` connects ipset to Xtables, while `IP_SET` and per-type ipset symbols are provided by the sourced ipset Kconfig and built through the `ipset/` subdirectory.

## Risks
Dependency mistakes can silently remove modules from builds or expose invalid combinations. Several options use defaults for non-advanced configurations, so changing defaults can alter common distro kernel behavior. The Kconfig also carries compatibility options for legacy Xtables, so refactoring can break old userspace tools even when nftables still builds.

## Test/Build Signals
Useful signals are Kconfig parsing, `oldconfig`/`allmodconfig` coverage, and verifying that selected symbols produce matching objects in `net/netfilter/Makefile`. For this subset, enabling `IP_SET`, `NETFILTER_XT_SET`, and representative bitmap/hash ipset types should build the core netfilter object plus the ipset modules.

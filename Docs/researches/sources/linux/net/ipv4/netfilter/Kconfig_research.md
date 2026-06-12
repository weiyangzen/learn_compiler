# Research: sources/linux/net/ipv4/netfilter/Kconfig

## Purpose
Defines IPv4 and ARP netfilter configuration options, dependencies, defaults, help text, and compatibility selectors for nf_tables, xtables, legacy iptables/arptables, NAT helpers, matches, targets, logging, defragmentation, and duplicate/reject support.

## Important APIs/Data Structures
The file is declarative Kconfig, not C API. Important symbols include `NF_DEFRAG_IPV4`, `IP_NF_IPTABLES_LEGACY`, `NF_TABLES_IPV4`, `NFT_REJECT_IPV4`, `NFT_DUP_IPV4`, `NFT_FIB_IPV4`, `NF_DUP_IPV4`, `NF_REJECT_IPV4`, `NF_NAT_H323`, `IP_NF_IPTABLES`, `IP_NF_FILTER`, `IP_NF_NAT`, `IP_NF_MANGLE`, `IP_NF_RAW`, `IP_NF_SECURITY`, `IP_NF_ARPTABLES`, `IP_NF_ARPFILTER`, and `IP_NF_ARP_MANGLE`.

## Control Flow
Menu visibility depends on `INET && NETFILTER`. nf_tables-related symbols are nested under `NF_TABLES` and `NF_TABLES_IPV4`. Legacy iptables features are nested under `IP_NF_IPTABLES`, while NAT targets are further nested under `IP_NF_NAT`. ARP legacy support is separate and can also feed nft compatibility through `NFT_COMPAT_ARP`.

## Dependencies
Depends on higher-level networking symbols such as `NETFILTER`, `NETFILTER_XTABLES`, `NETFILTER_XTABLES_LEGACY`, `NF_TABLES`, `NF_NAT`, `NF_CONNTRACK`, `SECURITY`, `NETFILTER_ADVANCED`, and helper-specific conntrack symbols. Several entries are compatibility shims that select newer generic xtables modules.

## Integration Points
Controls which files in this directory are compiled by the Makefile and which user-visible netfilter features appear in kernel configuration. It connects old iptables/arptables options to generic xtables implementations and nf_tables feature modules.

## Risks
Dependency errors can expose modules without required core support or hide compatibility options needed by legacy userland. Defaults such as `m if NETFILTER_ADVANCED=n` affect distro build behavior. Compatibility-only options that select generic targets must stay aligned with Makefile object names and module aliases.

## Test/Build Signals
Useful signals are `oldconfig` behavior, allmodconfig/allyesconfig builds, minimal configs with only nftables or only legacy iptables, and module presence for options referenced in help text such as `ipt_rpfilter`, `nf_dup_ipv4`, `arpt_mangle`, and H.323 NAT.

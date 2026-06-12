# Research: sources/linux/net/ipv6/netfilter/Kconfig

## Purpose
This Kconfig file defines the IPv6 netfilter configuration surface. It selects legacy ip6tables support, nftables IPv6 support, shared IPv6 netfilter helpers, individual xtables matches and targets, and related table modules.

## Important APIs/Data Structures
The important entities are Kconfig symbols rather than C APIs. Key symbols include `IP6_NF_IPTABLES_LEGACY`, `IP6_NF_IPTABLES`, `NF_TABLES_IPV6`, `NF_REJECT_IPV6`, `NF_DUP_IPV6`, `NF_LOG_IPV6`, `IP6_NF_FILTER`, `IP6_NF_MANGLE`, `IP6_NF_RAW`, `IP6_NF_SECURITY`, `IP6_NF_NAT`, match symbols such as `IP6_NF_MATCH_AH`, and target symbols such as `IP6_NF_TARGET_REJECT`, `IP6_NF_TARGET_SYNPROXY`, and `IP6_NF_TARGET_NPT`.

## Control Flow
Configuration is gated by `INET && IPV6 && NETFILTER`. nftables-only options appear under `NF_TABLES` and `NF_TABLES_IPV6`; legacy xtables options appear under `IP6_NF_IPTABLES`. Many symbols are tristate modules and either select lower-level helpers or depend on table availability. Compatibility symbols such as HL and MASQUERADE select shared xtables implementations.

## Dependencies
Dependencies tie IPv6 netfilter to `NETFILTER_XTABLES`, `NETFILTER_XTABLES_LEGACY`, `NETFILTER_ADVANCED`, `NF_CONNTRACK`, `NF_NAT`, `SECURITY`, `NFT_COMPAT`, and `SYN_COOKIES` where appropriate.

## Integration Points
The symbols directly drive `net/ipv6/netfilter/Makefile` object inclusion. They also determine which userspace features ip6tables or nftables can request and which modules can be autoloaded by match/target names.

## Risks
Several options are backwards-compat selectors, so disabling advanced or legacy support can silently change which modules are available. Some target symbols depend on either legacy tables or nft compatibility, which matters for deployments migrating from iptables-legacy to nft-backed iptables.

## Test/Build Signals
Build signals are visible in generated `.config` and object selection. Useful checks include enabling `IP6_NF_IPTABLES_LEGACY` plus `IP6_NF_FILTER` for `ip6table_filter.o`, enabling match symbols for `ip6t_*.o`, and verifying selected helpers such as `NF_REJECT_IPV6`, `NETFILTER_SYNPROXY`, or `NF_NAT`.

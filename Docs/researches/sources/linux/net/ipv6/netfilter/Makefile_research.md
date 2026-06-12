# Research: sources/linux/net/ipv6/netfilter/Makefile

## Purpose
The Makefile maps IPv6 netfilter Kconfig symbols to built objects. It is the build integration layer for legacy ip6tables tables, defragmentation, socket/tproxy helpers, reject/dup helpers, nftables IPv6 modules, xtables matches, and xtables targets.

## Important APIs/Data Structures
The important build variables are `obj-$(CONFIG_...)` assignments and the composite object `nf_defrag_ipv6-y`, which groups `nf_defrag_ipv6_hooks.o` and `nf_conntrack_reasm.o` into `nf_defrag_ipv6.o`.

## Control Flow
Kbuild evaluates each `obj-*` assignment according to the corresponding config value. Built-in `y` links objects into the kernel; module `m` builds loadable modules. Link order is explicitly called out for the legacy table objects, with `ip6_tables.o` listed before table modules such as filter, mangle, raw, security, and nat.

## Dependencies
Dependencies are encoded indirectly through Kconfig. This file assumes Kconfig has already ensured required symbols such as `IP6_NF_IPTABLES_LEGACY`, `NF_TABLES_IPV6`, `NF_REJECT_IPV6`, and match/target-specific symbols are valid.

## Integration Points
The file connects symbols from `netfilter/Kconfig` to C sources in the same directory. For the listed files, it builds `ip6_tables.o`, `ip6table_filter.o`, `ip6t_NPT.o`, `ip6t_REJECT.o`, `ip6t_SYNPROXY.o`, and match modules including `ip6t_ah.o`, `ip6t_eui64.o`, `ip6t_frag.o`, `ip6t_hbh.o`, `ip6t_ipv6header.o`, `ip6t_mh.o`, `ip6t_rpfilter.o`, `ip6t_rt.o`, and `ip6t_srh.o`.

## Risks
Incorrect object ordering can break legacy table registration expectations. Missing or mismatched Kconfig symbols cause modules to disappear from builds even when source files compile independently.

## Test/Build Signals
Build signals include generated object lists under Kbuild, module artifacts for `m` configs, and successful composite construction for `nf_defrag_ipv6.o`. A practical check is that each enabled `CONFIG_IP6_NF_MATCH_*` or `CONFIG_IP6_NF_TARGET_*` produces its corresponding `ip6t_*.o`.

# Research: sources/linux/net/netfilter/Makefile

## Purpose
This Makefile maps Netfilter Kconfig symbols to core objects, composite modules, nfnetlink services, conntrack/NAT helpers, nf_tables expressions, flow table support, Xtables matches/targets, ipset, IPVS, and lwtunnel hook support.

## Important APIs/Data Structures
- Composite object variables include `netfilter-objs`, `nf_conntrack-y`, `nf_nat-y`, `nf_tables-objs`, and `nf_flow_table-objs`.
- `obj-$(CONFIG_...) += ...` lines bind configuration symbols to built-in or module output.
- Conditional blocks add BTF/BPF helper objects for conntrack/NAT/flow table depending on built-in versus module mode.

## Control Flow
Kbuild expands composite object lists first, then includes objects when their `CONFIG_*` values are `y` or `m`. The core `netfilter.o` is produced from `core.o nf_log.o nf_queue.o nf_sockopt.o utils.o`; nf_tables and conntrack have larger composite object lists; `obj-$(CONFIG_IP_SET) += ipset/` delegates ipset builds to the subdirectory Makefile.

## Dependencies
Dependencies are primarily declared in Kconfig, while this file assumes the selected symbols are valid. The subdirectory integration depends on `sources/linux/net/netfilter/ipset/Makefile` for ipset internals and type modules.

## Integration Points
`core.c` is part of the `netfilter.o` composite. The ipset directory is built only when `CONFIG_IP_SET` is enabled. `xt_set.o`, controlled by `NETFILTER_XT_SET`, is the Xtables integration point for sets managed by `ip_set_core.c`.

## Risks
Object list drift can cause symbols to be configured but not linked, or linked without required helpers. Conditional BTF object inclusion differs between built-in and module builds, which can hide coverage gaps. Composite modules require every listed object to compile under the same configuration assumptions.

## Test/Build Signals
Strong signals are `make olddefconfig`, `make net/netfilter/`, and allmodconfig/modular builds that exercise `CONFIG_NETFILTER`, `CONFIG_NF_CONNTRACK`, `CONFIG_NF_TABLES`, `CONFIG_NETFILTER_XTABLES`, and `CONFIG_IP_SET`. For this subset, verify that `core.o` contributes to `netfilter.o` and `ipset/` is entered when `IP_SET` is selected.

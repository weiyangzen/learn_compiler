# Research: sources/linux/net/ipv6/netfilter/ip6_tables.c

## Purpose
`ip6_tables.c` is the legacy IPv6 iptables engine. It evaluates IPv6 xtables rules on packets, validates and translates userspace table replacements, manages counters, supports compat userspace layouts, registers sockopt control handlers, and exposes table registration APIs to IPv6 table modules.

## Important APIs/Data Structures
Exported APIs are `ip6t_alloc_initial_table`, `ip6t_register_table`, `ip6t_unregister_table_exit`, and `ip6t_do_table`. Important structures include `struct ip6t_entry`, `struct ip6t_ip6`, `struct ip6t_replace`, `struct ip6t_getinfo`, `struct ip6t_get_entries`, `struct xt_table`, `struct xt_table_info`, `struct xt_match`, `struct xt_target`, and compat variants such as `struct compat_ip6t_replace`. Built-in targets are `XT_STANDARD_TARGET` and `XT_ERROR_TARGET`.

## Control Flow
Packet evaluation starts in `ip6t_do_table`: it selects the hook's entry chain, matches IPv6 source/destination/interface/protocol with `ip6_packet_match`, invokes each xt match, updates per-CPU counters, executes standard jumps/returns/verdicts or target callbacks, and honors hotdrop. Table replacement copies userspace entries, validates entry sizes and hook/underflow offsets, proves jump graph safety with `mark_source_chains`, resolves match/target modules, checks each extension, swaps the table under xtables locking, returns old counters, and cleans old entries. Sockopt handlers dispatch `IP6T_SO_SET_REPLACE`, `IP6T_SO_SET_ADD_COUNTERS`, `IP6T_SO_GET_INFO`, `IP6T_SO_GET_ENTRIES`, and revision queries.

## Dependencies
The file depends on IPv6 header parsing, netfilter hook state, xtables core, module autoloading, per-CPU counters and seqcounts, proc/user copy helpers, compat infrastructure, nf logging for TRACE, and per-net namespace xt proto initialization.

## Integration Points
IPv6 table modules call `ip6t_register_table` with an initial replacement blob and hook templates, then use `ip6t_do_table` as their hook evaluator. Userspace ip6tables communicates through the registered `nf_sockopt_ops`. Individual match and target modules integrate through `xt_request_find_match`, `xt_request_find_target`, and extension check/destroy callbacks.

## Risks
This file handles untrusted userspace table blobs, so offset, size, loop, hook, and compat conversion validation are high risk. Packet path changes are performance-sensitive and run under bottom-half-disabled sections. Counter copying must tolerate concurrent packet updates. Module reference counting and cleanup paths must remain balanced when translation fails partway through.

## Test/Build Signals
Build signals include registration of built-in targets, sockopt ops, and pernet `xt_proto_init`. Runtime signals include successful `ip6tables-save`/restore operations, correct rule counters, rejection of invalid jumps or malformed entries with `-EINVAL`/`-ELOOP`, compat userspace success when enabled, and packet verdicts matching configured chains.

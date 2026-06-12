# Research: sources/linux/net/ipv4/netfilter/ip_tables.c

## Purpose
Implements the legacy IPv4 iptables core: rule matching, table traversal, target invocation, table replacement from userspace, counter snapshots, compat conversion, sockopt control, per-net xtables initialization, and exported APIs used by IPv4 table modules.

## Important APIs/Data Structures
Exports `ipt_alloc_initial_table`, `ipt_register_table`, `ipt_unregister_table_exit`, and `ipt_do_table`. Important structures include `struct ipt_entry`, `struct ipt_ip`, `struct ipt_replace`, `struct ipt_getinfo`, `struct ipt_get_entries`, `struct xt_table`, `struct xt_table_info`, `struct xt_entry_match`, `struct xt_entry_target`, and compat variants. Built-in targets are standard verdict and error targets.

## Control Flow
`ipt_do_table` evaluates packets from a hook entry, checks IPv4 addresses, interfaces, protocol, fragment flags, calls each match extension, updates per-CPU counters, then executes standard jumps/returns/verdicts or extension targets. Table replacement copies a userspace blob, validates entry offsets, hook and underflow positions, detects loops with `mark_source_chains`, resolves match/target modules, checks each extension, then atomically swaps the table and returns old counters. Sockopt handlers require `CAP_NET_ADMIN` and support replace, add counters, info, entries, and revision queries.

## Dependencies
Depends on x_tables core, IPv4 headers, nf_log trace support when enabled, module autoloading, uaccess/sockptr copying, per-net protocol storage, per-CPU counters, seqcounts, and optional `CONFIG_NETFILTER_XTABLES_COMPAT`.

## Integration Points
Concrete table modules (`iptable_filter`, `iptable_mangle`, `iptable_nat`, `iptable_raw`, `iptable_security`) register tables and hook operations using this core. Match/target modules such as `ipt_ah`, `ipt_ECN`, `ipt_REJECT`, `ipt_SYNPROXY`, and `ipt_rpfilter` are resolved through x_tables. Legacy userspace talks through the `IPT_*` sockopt ABI.

## Risks
This file is a security-sensitive parser and interpreter for privileged userspace rule blobs. Offset validation, compat jump translation, loop detection, stack bounds, module reference counting, and cleanup paths must stay correct. Packet-path recursion via duplicate/reject/synproxy interactions relies on jumpstack handling. Counter snapshots need seqcount consistency under concurrent packet traversal.

## Test/Build Signals
Builds as `ip_tables.o` under legacy support. Runtime tests should cover table list/replace/get entries, match/target autoload, invalid offset/loop rejection, counter addition and snapshot, tracing, 32-bit compat userspace, and packet verdicts across jumps, gotos, returns, and extension targets.

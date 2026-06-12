# Research: sources/linux/include/linux/netfilter_ipv6/ip6_tables.h

## Purpose
Declares the IPv6 ip6tables kernel table interface built on x_tables.

## Important APIs/Data Structures
`ip6t_register_table()`, `ip6t_unregister_table_pre_exit()`, and `ip6t_unregister_table_exit()` manage IPv6 tables. `ip6t_standard` and `ip6t_error` wrap IPv6 entries with standard/error targets. Initialization macros create built-ins. `ip6t_alloc_initial_table()` and `ip6t_do_table()` allocate and run tables.

## Control Flow
IPv6 netfilter hooks dispatch packets to `ip6t_do_table()`, which traverses IPv6 entries, evaluates x_tables matches, and invokes targets for verdicts.

## Dependencies
Depends on UAPI ip6tables definitions, IPv6 netfilter hook definitions, skb and netfilter hook state types, and x_tables.

## Integration Points
Implements the ip6tables-compatible path for IPv6 filter/nat/mangle/raw/security tables and extension modules.

## Risks
IPv6 match state must handle extension headers and fragmented packets correctly. Table replacement and unregister paths must synchronize with hook traversal. ABI-sensitive entry sizes must align with userspace.

## Test/Build Signals
Builds with IPv6 ip6tables. Tests should load/reload tables, process extension-header packets, run NAT/mangle cases, and verify teardown under traffic.

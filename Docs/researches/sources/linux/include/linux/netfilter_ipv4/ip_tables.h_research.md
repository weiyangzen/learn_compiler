# Research: sources/linux/include/linux/netfilter_ipv4/ip_tables.h

## Purpose
Declares the IPv4 iptables kernel table interface built on x_tables.

## Important APIs/Data Structures
`ipt_register_table()`, `ipt_unregister_table_pre_exit()`, and `ipt_unregister_table_exit()` manage IPv4 tables per net namespace. `ipt_standard` and `ipt_error` pair IPv4 entries with standard/error targets. Initialization macros create built-in entries. `ipt_alloc_initial_table()` and `ipt_do_table()` allocate and run tables. Compat builds define `compat_ipt_entry` and `compat_ipt_get_target()`.

## Control Flow
IPv4 hook ops call `ipt_do_table()` with hook state and skb. Table traversal uses IPv4-specific entry metadata and shared x_tables match/target callbacks to produce a verdict.

## Dependencies
Depends on interface, inet, init, IPv4 header, skb, UAPI iptables definitions, and x_tables.

## Integration Points
The main IPv4 rule engine for iptables-compatible filter/nat/mangle/raw/security tables, sharing extension modules with x_tables.

## Risks
Rule offsets, target alignment, and compat layout are ABI-sensitive. Hook registration must match table valid hooks and teardown ordering to avoid packets entering freed tables.

## Test/Build Signals
Builds with IPv4 iptables and optional compat. Tests should load built-in tables, replace rules under traffic, verify standard/error targets, run NAT/mangle paths, and test 32-bit userspace compatibility.

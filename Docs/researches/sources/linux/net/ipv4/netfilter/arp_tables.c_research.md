# Research: sources/linux/net/ipv4/netfilter/arp_tables.c

## Purpose
Implements the legacy arptables core for ARP packet filtering. It provides ARP rule matching, table traversal, table replacement from userspace, counter handling, compat translation, sockopt handlers, and exported registration APIs used by ARP table modules.

## Important APIs/Data Structures
Exports `arpt_alloc_initial_table`, `arpt_register_table`, `arpt_unregister_table`, and `arpt_do_table`. Important structures include `struct arpt_entry`, `struct arpt_arp`, `struct arpt_replace`, `struct arpt_getinfo`, `struct arpt_get_entries`, `struct xt_table`, `struct xt_table_info`, and compat variants under `CONFIG_NETFILTER_XTABLES_COMPAT`. Built-in targets are `XT_STANDARD_TARGET` and `XT_ERROR_TARGET`.

## Control Flow
Packet evaluation starts at `arpt_do_table`, pulls enough ARP header data, matches protocol/hardware fields, sender/target addresses, and interface names, updates per-CPU counters, then follows standard targets, jumps, returns, or extension targets. Userspace table replacement flows through sockopt `ARPT_SO_SET_REPLACE`, copies rules, validates entry sizes/hooks/underflows, detects loops with `mark_source_chains`, resolves targets, then atomically swaps the xt table.

## Dependencies
Depends on x_tables core, ARP netfilter headers, netdevice metadata, capability checks, module autoloading, vmalloc, uaccess, per-net xt protocol initialization, and optional compat support.

## Integration Points
Table modules such as `arptable_filter.c` register concrete ARP tables through `arpt_register_table` and use `arpt_do_table` as their hook evaluator. Legacy userspace controls tables through `nf_sockopt_ops` on `PF_INET` with ARPT control ranges. Target modules like `arpt_mangle.c` register ARP-family xt targets consumed by this core.

## Risks
Rule blobs are privileged userspace input with many offset and size fields; validation errors can cause out-of-bounds traversal or bad target resolution. Compat conversion must preserve jump offsets, hook offsets, and underflow entries. Counter snapshots rely on per-CPU seqcounts. The packet path assumes ARP layout matches device address lengths, with special handling for FireWire targets.

## Test/Build Signals
Builds under `CONFIG_IP_NF_ARPTABLES`. Runtime signals include `arptables-legacy -L`, replace/add counter operations, ARP filter table registration, compat 32-bit userspace rule operations, loop rejection, and correct packet verdicts/counters for ARP in/out/forward hooks.

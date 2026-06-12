# Research: sources/linux/net/bridge/netfilter/ebtables.c

## Purpose
This file implements the legacy ebtables core: table registration, rule evaluation, userspace table replacement, counter management, match/watcher/target validation, compatibility translation, and sockopt control handling.

## Important APIs/data structures
Key structures are `struct ebt_pernet`, `struct ebt_template`, `struct ebt_table`, `struct ebt_table_info`, `struct ebt_entries`, `struct ebt_entry`, per-CPU `struct ebt_counter` arrays, and `struct ebt_chainstack`. Exported APIs include `ebt_do_table()`, `ebt_register_table()`, `ebt_unregister_table_pre_exit()`, `ebt_unregister_table()`, `ebt_register_template()`, and `ebt_unregister_template()`. The built-in `ebt_standard_target` represents standard verdicts and chain jumps.

## Control flow
At initialization the file registers per-net state, the standard target, and sockopts. Packet evaluation starts in `ebt_do_table()`, performs basic Ethernet/device/logical-bridge matching, runs extension matches and watchers, updates per-CPU counters, executes targets, handles standard verdicts, and follows user-defined-chain jumps with a per-CPU chain stack. Userspace replacement enters through `do_replace()` or compat variants, copies the blob, verifies hook pointers and entry sizes, checks chain ordering and loops, resolves and validates xtables extensions, swaps the table under lock, returns old counters if requested, and cleans old extension references.

## Dependencies
It depends on xtables match/target registration, bridge private helpers for logical in/out device matching, net namespace generic storage, netfilter sockopts, vmalloc allocation, audit logging, RCU-safe hook teardown, and optional `CONFIG_NETFILTER_XTABLES_COMPAT` translation.

## Integration points
Table modules such as `ebtable_filter.c`, `ebtable_nat.c`, and `ebtable_broute.c` register templates and per-net tables through this core. Extension modules register xtables matches or targets that this core resolves during rule replacement and invokes during packet evaluation. Userspace communicates through legacy ebtables sockopts.

## Risks
The userspace rule blob parser is security-sensitive because offsets, sizes, hooks, jumps, counters, and extension payloads are user-controlled. Chain loop detection and jump target validation must prevent infinite traversal. Counter arrays are per-CPU and require correct aggregation under write locks. Compat translation is complex, especially variable-sized matches such as `among`. Module references must be balanced when tables become empty, are replaced, or fail validation.

## Test/build signals
Build with `CONFIG_BRIDGE_NF_EBTABLES_LEGACY` and with/without `CONFIG_NETFILTER_XTABLES_COMPAT`. Runtime signals include legacy ebtables table replacement, user-defined chain jumps/returns, invalid loop rejection, match/watcher/target module autoload, counter get/set, 32-bit userspace compatibility, per-net namespace creation/destruction, and packet verdict behavior for accept/drop/continue/return.

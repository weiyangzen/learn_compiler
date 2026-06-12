# Research: sources/linux/include/linux/netfilter/x_tables.h

## Purpose
Defines the core in-kernel x_tables interface shared by iptables, ip6tables, arptables, ebtables compatibility layers, and match/target extensions.

## Important APIs/Data Structures
`xt_action_param` passes packet context to match/target callbacks. `xt_mtchk_param`, `xt_tgchk_param`, and destructor variants pass rule insertion/destruction context. `xt_match` and `xt_target` describe extension modules, callbacks, sizes, families, protocols, hooks, and compat converters. `xt_table` and `xt_table_info` describe registered tables, hook entries, underflows, jump stacks, and packed entries. Registration, lookup, checking, replacement, counter, hook allocation, and template APIs are declared. Inline helpers expose net/input/output/hook/family, recursive sequence counters, interface-name comparison, and percpu counter access.

## Control Flow
Tables register match/target extensions and table metadata. Packet traversal calls table code, which iterates entries, evaluates matches through `xt_action_param`, invokes a target verdict, and updates counters. Rule replacement validates offsets, hooks, match/target sizes, and user copies before swapping `xt_table_info`.

## Dependencies
Depends on netdevice, static keys, netfilter core, UAPI x_tables structures, IPv4 netfilter hook counts, percpu seqcount primitives, and optional compat support.

## Integration Points
Provides the extension ABI for IPv4, IPv6, ARP, and bridge table headers in this work item. It also integrates with module loading, proc names, net namespaces, nf hook ops, and 32-bit compat userspace.

## Risks
Entry offset validation and userspace/kernel size conversions are security-sensitive. Recursive sequence counter helpers require preemption and softirq constraints. Compat alignment must match userspace ABI. Extension callbacks may hotdrop packets if parsing fails.

## Test/Build Signals
Builds with `CONFIG_NETFILTER_XTABLES` and optional compat. Tests should cover match/target registration, table replacement, counter copying under traffic, compat rule loading, TEE recursion, interface masks, and invalid offset rejection.

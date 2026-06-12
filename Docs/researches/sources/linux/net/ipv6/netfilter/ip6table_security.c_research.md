# Research: sources/linux/net/ipv6/netfilter/ip6table_security.c

## Purpose
This file implements the legacy IPv6 ip6tables `security` table. It is intended for Mandatory Access Control policy rules that need to be evaluated separately from discretionary access control filtering.

## Important APIs/Data Structures
`security_table` is an `xt_table` named `security`, valid at LOCAL_IN, FORWARD, and LOCAL_OUT, using `NFPROTO_IPV6` and priority `NF_IP6_PRI_SECURITY`. `sectbl_ops` stores hook operations allocated for `ip6t_do_table()`. `ip6table_security_net_ops` controls per-network namespace table lifetime.

## Control Flow
Module init allocates netfilter hook ops, registers pernet operations, and registers the x_tables template. For each namespace, `ip6table_security_table_init()` allocates the initial table and registers it with the generated hook ops. Pre-exit removes the table from active lookup with `xt_unregister_table_pre_exit()`, and exit calls `ip6t_unregister_table_exit()`. Module exit unregisters the template and pernet callbacks and frees the hook ops.

## Dependencies
The file depends on `linux/netfilter_ipv6/ip6_tables.h` for ip6tables table registration and `linux/slab.h` for memory management. Packet evaluation depends entirely on x_tables rule evaluation via `ip6t_do_table()`.

## Integration Points
The table integrates with netfilter hook ordering after other packet processing stages at `NF_IP6_PRI_SECURITY`. It is visible to legacy ip6tables userspace and can be used by MAC systems that install security table rules.

## Risks
The hook set is intentionally narrower than mangle/filter-style tables. Adding or changing hooks would affect MAC policy semantics and ordering. Cleanup ordering must preserve the pre-exit/exit split so in-flight packets do not see freed table state.

## Test/Build Signals
Build coverage requires legacy IPv6 iptables security table support. Runtime signals include table presence in ip6tables, rule evaluation at LOCAL_IN/FORWARD/LOCAL_OUT only, and clean table removal during namespace destruction or module unload.

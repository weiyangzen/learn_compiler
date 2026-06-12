# Research: sources/linux/net/ipv6/netfilter/ip6table_filter.c

## Purpose
`ip6table_filter.c` registers the legacy IPv6 `filter` table for local input, forwarding, and local output. It supplies the table metadata, initial chains, per-net namespace lifecycle, and hook operations that call the ip6tables evaluator.

## Important APIs/Data Structures
The central data structure is `packet_filter`, a `struct xt_table` named `filter` with valid hooks `LOCAL_IN`, `FORWARD`, and `LOCAL_OUT` at priority `NF_IP6_PRI_FILTER`. `filter_ops` stores allocated hook ops. The module parameter `forward` controls the default FORWARD chain policy in the initial table.

## Control Flow
Module init allocates hook ops via `xt_hook_ops_alloc`, registers pernet operations, then registers an xtables template. Table initialization allocates an initial table with `ip6t_alloc_initial_table`, adjusts the FORWARD verdict according to the `forward` parameter, and calls `ip6t_register_table`. Per-net init eagerly creates the table only when default forwarding is disabled; otherwise template registration can instantiate it. Pre-exit unregisters the table from hooks, and exit frees the table through `ip6t_unregister_table_exit`.

## Dependencies
The file depends on `ip6_tables.c` exported APIs, xtables template/hook allocation helpers, netfilter IPv6 hook priorities, module parameters, slab allocation, and per-network namespace operations.

## Integration Points
It is selected by `CONFIG_IP6_NF_FILTER` and linked after `ip6_tables.o`. The table's hook ops run `ip6t_do_table`, and REJECT or other filter-table targets can attach to chains created here.

## Risks
The `forward` module parameter changes the initial FORWARD policy, so build or boot-time settings can alter network forwarding behavior before userspace rules load. Template and pernet registration must unwind correctly to avoid dangling hook ops or tables.

## Test/Build Signals
Build signals include `ip6table_filter.o` when `CONFIG_IP6_NF_FILTER` is enabled. Runtime signals include the `filter` table appearing to ip6tables, hooks firing on INPUT/FORWARD/OUTPUT, and the default FORWARD policy matching the `forward` parameter.

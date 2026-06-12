# Research: sources/linux/net/ipv6/netfilter/ip6table_nat.c

## Purpose
This file implements the legacy ip6tables IPv6 `nat` table and connects it to the nf_nat IPv6 hook registration layer. It provides NAT rule lookup at destination NAT and source NAT points for PRE_ROUTING, LOCAL_OUT, POST_ROUTING, and LOCAL_IN.

## Important APIs/Data Structures
`nf_nat_ipv6_table` describes the x_tables table named `nat`. `nf_nat_ipv6_ops` is the static hook template array that invokes `ip6t_do_table()` at `NF_IP6_PRI_NAT_DST` or `NF_IP6_PRI_NAT_SRC`. `struct ip6table_nat_pernet` stores the per-namespace duplicated hook array in `nf_nat_ops`, and `ip6table_nat_net_id` indexes that pernet storage.

## Control Flow
Module init registers pernet storage first, then registers the table template. Per namespace initialization allocates and registers the initial x_tables NAT table, then calls `ip6t_nat_register_lookups()`. That function finds the registered table, duplicates `nf_nat_ipv6_ops`, sets each hook's `priv` pointer to the table, and registers each hook via `nf_nat_ipv6_register_fn()`. On partial failure it unregisters already installed hooks and frees the duplicated array through RCU. Namespace pre-exit unregisters NAT lookups before unregistering the table.

## Dependencies
The file depends on IPv6 ip_tables, generic netfilter hook constants, and `net/netfilter/nf_nat.h` for the NAT registration API. It also depends on pernet generic storage because the duplicated hook array is namespace-owned.

## Integration Points
It bridges legacy ip6tables rules into the nf_nat IPv6 hook pipeline. Userspace sees the legacy `nat` table; nf_nat sees registered functions for the NAT hook points; x_tables rule evaluation happens through `ip6t_do_table()` with the table passed as hook private data.

## Risks
Ordering matters: pernet storage must exist before lookup registration. Failure cleanup must keep table unregister and hook unregister ordered so packets do not observe freed table state. RCU freeing of hook arrays means teardown tests should account for grace periods.

## Test/Build Signals
Build signals include successful compilation with IPv6 NAT and legacy iptables support. Runtime signals include `ip6tables -t nat` table availability, adding DNAT/SNAT rules, packet traversal at the four supported hooks, and clean namespace/module teardown after active NAT rules.

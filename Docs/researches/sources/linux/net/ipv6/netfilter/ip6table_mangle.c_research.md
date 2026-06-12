# Research: sources/linux/net/ipv6/netfilter/ip6table_mangle.c

## Purpose
This file implements the legacy ip6tables `mangle` table for IPv6. The table is available at PRE_ROUTING, LOCAL_IN, FORWARD, LOCAL_OUT, and POST_ROUTING and is intended for packet metadata/header changes before later routing or delivery decisions.

## Important APIs/Data Structures
The core table descriptor is `packet_mangler`, an `xt_table` named `mangle` with `NFPROTO_IPV6` and priority `NF_IP6_PRI_MANGLE`. `mangle_ops` stores the generated hook operations allocated by `xt_hook_ops_alloc()`. The net namespace lifecycle is handled by `ip6table_mangle_net_ops`.

## Control Flow
Module init allocates hook ops, registers per-net callbacks, and registers an x_tables template. Per namespace table creation allocates an initial `ip6t_replace` and registers the table with `ip6t_register_table()`. Runtime packets enter `ip6table_mangle_hook()`. LOCAL_OUT packets use `ip6t_mangle_out()`, which snapshots source address, destination address, mark, hop limit, and flow label before running `ip6t_do_table()`. If mangle rules changed routing-sensitive fields and the packet was not dropped or stolen, it calls `ip6_route_me_harder()`.

## Dependencies
It depends on x_tables/ip6tables infrastructure in `linux/netfilter_ipv6/ip6_tables.h`, IPv6 helpers from `net/ipv6.h`, netfilter hook priorities, and slab allocation for the generated hook ops and replacement table.

## Integration Points
The table is exposed as the IPv6 legacy `mangle` table. It integrates with netfilter hooks through generated `nf_hook_ops`, with x_tables userspace rule loading through the template/table registration path, and with IPv6 routing through `ip6_route_me_harder()` after LOCAL_OUT modifications.

## Risks
LOCAL_OUT rerouting is essential; missed reroute after address, mark, hop limit, or flow label changes can send packets using stale routes. Conversely, reroute failure turns the verdict into `NF_DROP_ERR(err)`. The code assumes rule evaluation leaves enough IPv6 header linear data for direct header access.

## Test/Build Signals
Build coverage comes from enabling legacy IPv6 iptables mangle support. Runtime signals include successful module load/unload, table visibility to ip6tables, namespace teardown without leaks, and LOCAL_OUT tests where rules alter destination or mark and the packet is rerouted or dropped on route failure.

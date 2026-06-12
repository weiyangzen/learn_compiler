# Research: sources/linux/net/ipv4/netfilter/iptable_nat.c

## Purpose
Provides the legacy IPv4 iptables `nat` table and registers its lookup hooks with the IPv4 NAT core.

## Important APIs/Data Structures
Defines `struct iptable_nat_pernet` with per-net `nf_nat_ops`, `nf_nat_ipv4_table` named `"nat"`, and `nf_nat_ipv4_ops` for prerouting, postrouting, local-out, and local-in NAT priorities. Per-net storage id is `iptable_nat_net_id`.

## Control Flow
Module init registers per-net storage before registering the xt table template. Table initialization allocates and registers an initial `nat` table, then duplicates the NAT hook templates, attaches the xt table as hook private data, and registers each hook through `nf_nat_ipv4_register_fn`. On failure it unregisters previously registered hooks and tears down the table.

## Dependencies
Depends on `ip_tables.c`, `NF_NAT`, conntrack-selected Kconfig, IPv4 NAT hook registration, RCU freeing for hook ops, and per-net generic storage.

## Integration Points
The NAT core calls `ipt_do_table` through registered hook operations. Userspace installs NAT rules through legacy iptables table replacement, while NAT targets come from generic xt NAT support selected by Kconfig.

## Risks
Per-net storage must exist before table init because hook registration stores per-net ops there. Hook registration must be all-or-nothing to avoid partial NAT behavior. Pre-exit unregisters NAT hooks before removing table lookups to avoid callbacks into freed table state.

## Test/Build Signals
Tests should load the nat table, add DNAT/SNAT/MASQUERADE-style rules, confirm hooks run at correct priorities, verify namespace teardown unregisters hooks and table, and exercise failure cleanup with unavailable NAT registration.

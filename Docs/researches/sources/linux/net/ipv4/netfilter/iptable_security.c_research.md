# Research: sources/linux/net/ipv4/netfilter/iptable_security.c

## Purpose
Provides the legacy IPv4 iptables `security` table for Mandatory Access Control policy rules after discretionary filter decisions.

## Important APIs/Data Structures
Defines `security_table`, an `xt_table` named `"security"` with local-in, forward, and local-out hooks at priority `NF_IP_PRI_SECURITY`. `sectbl_ops` stores hook operations.

## Control Flow
Module init allocates hook ops with `ipt_do_table`, registers per-net operations, and registers an xt table template. Per-net table init allocates and registers an initial table. Pre-exit removes the table from lookup, exit frees it through `ipt_unregister_table_exit`, and module exit unregisters template/per-net state and frees hook ops.

## Dependencies
Depends on `CONFIG_SECURITY`, `ip_tables.c`, x_tables template/hook infrastructure, IPv4 netfilter hooks, and per-net lifecycle.

## Integration Points
Used by MAC frameworks or policy tooling that needs a separate iptables table after normal filter rules. Rule evaluation is delegated to `ipt_do_table`; userspace management uses the legacy iptables core.

## Risks
Priority ordering is the main semantic contract: this table must run after filter so DAC decisions happen first. Lifecycle ordering mirrors other table modules and must prevent callbacks into freed table state.

## Test/Build Signals
Builds under `CONFIG_IP_NF_SECURITY`. Runtime tests should confirm table visibility only when security support is enabled, rule evaluation on local-in/forward/local-out, priority after filter, and clean unload/namespace teardown.

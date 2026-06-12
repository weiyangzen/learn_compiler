# Research: sources/linux/net/ipv4/netfilter/iptable_filter.c

## Purpose
Provides the legacy IPv4 iptables `filter` table for local input, forwarding, and local output hooks.

## Important APIs/Data Structures
Defines `packet_filter`, an `xt_table` named `"filter"` with `FILTER_VALID_HOOKS` and priority `NF_IP_PRI_FILTER`. `filter_ops` stores generated hook operations. Module parameter `forward` controls the initial FORWARD policy, defaulting to accept.

## Control Flow
Module init allocates hook ops using `ipt_do_table`, registers per-net operations, and registers an xt table template. Table init allocates the initial table with `ipt_alloc_initial_table`, adjusts the FORWARD underflow verdict based on `forward`, and registers the table. When `forward` is true, per-net init defers table creation until template demand; when false, it eagerly initializes to enforce the nondefault policy.

## Dependencies
Depends on `ip_tables.c` exported APIs, x_tables template and hook allocation, IPv4 netfilter hooks, module parameters, and per-net subsystem lifecycle.

## Integration Points
This is the default table used by legacy iptables filtering and by targets such as `REJECT`. Packets are evaluated through `ipt_do_table`; userspace replacements are handled by the core iptables sockopt interface.

## Risks
Initial FORWARD policy handling is subtle because module parameter state affects namespace initialization. Lifecycle must unregister templates, per-net state, and hook ops in the correct order. Hook mask must align with initial table layout.

## Test/Build Signals
Tests should load the module with `forward=1` and `forward=0`, inspect initial chain policy, add input/forward/output rules, unload cleanly, and verify namespace teardown removes the filter table.

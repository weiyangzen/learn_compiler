# Research: sources/linux/net/bridge/netfilter/ebtable_nat.c

## Purpose
This file implements the legacy ebtables `nat` table for bridge MAC address translation at prerouting, local output, and postrouting.

## Important APIs/data structures
It defines three base chains (`PREROUTING`, `OUTPUT`, `POSTROUTING`), the `frame_nat` `struct ebt_table`, and three hook operations dispatching to `ebt_do_table()` for `NF_BR_PRE_ROUTING`, `NF_BR_LOCAL_OUT`, and `NF_BR_POST_ROUTING`.

## Control flow
Initialization registers per-net operations and an ebtables template. When a network namespace needs the nat table, `frame_nat_table_init()` registers table state and hooks. Runtime ebtables core evaluates configured DNAT/SNAT/redirect/arpreply rules at the relevant bridge hooks. Pre-exit unregisters hooks and exit releases table resources.

## Dependencies
It depends on legacy ebtables core APIs, netfilter bridge hook constants, and per-net lifecycle support. Specific NAT behavior is implemented in target modules such as `ebt_dnat.c`, `ebt_snat.c`, `ebt_redirect.c`, and `ebt_arpreply.c`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_T_NAT` and backs userspace `ebtables -t nat` commands. Its hook priorities position MAC rewriting before or after bridge forwarding decisions as appropriate for each hook.

## Risks
NAT target availability is separate from table availability, so userspace can have a nat table without every target module. Hook priority changes can alter packet classification and forwarding behavior. Namespace teardown must follow the pre-exit/exit split.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_T_NAT` and selected target modules. Runtime checks should exercise PREROUTING DNAT/redirect/arpreply, OUTPUT DNAT, POSTROUTING SNAT, default accept policies, and module/netns cleanup.

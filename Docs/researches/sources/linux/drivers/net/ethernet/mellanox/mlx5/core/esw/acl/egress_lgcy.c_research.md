# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/egress_lgcy.c

## Purpose
This file implements legacy-mode E-Switch egress ACL setup for vports. It enforces configured VST VLAN/QoS behavior by allowing traffic that matches the vport VLAN rule and dropping all other egress traffic, optionally counting drops.

## Important APIs/Data Structures
- `esw_acl_egress_lgcy_setup` creates or refreshes the egress ACL table, VLAN allow rule, and final drop rule.
- `esw_acl_egress_lgcy_cleanup` removes rules, groups, table, and drop counter.
- `vport->egress.legacy.drop_rule`, `drop_grp`, and `drop_counter` hold legacy-specific resources.
- Shared helpers from `helper.c` create/destroy ACL tables, VLAN groups, VLAN rules, and egress tables.

## Control Flow
Setup first creates or reuses a drop counter if the device supports E-Switch egress ACL flow counters. It destroys any existing legacy egress rules, and if neither VLAN nor QoS is configured it performs full cleanup and returns.

When ACL resources are needed, setup creates an egress ACL table with two FTE slots, creates a VLAN group at index 0 and a drop group at index 1, then installs the allowed VLAN rule. If steering VST mode is active, the VLAN rule also pops the VLAN tag. Finally it adds a catch-all drop rule, optionally with a counter destination.

Cleanup destroys the VLAN/drop rules, flow groups, ACL table, and persistent drop counter.

## Dependencies
The file depends on mlx5 E-Switch/vport structures, flow steering APIs, flow counters, capability macros for egress ACL counters, and helper functions declared in `helper.h` and legacy ACL interfaces from `lgcy.h`.

## Integration Points
Legacy E-Switch mode invokes these functions when vport VLAN/QoS state changes or when legacy ACL state is torn down. The shared ACL helper code owns the common table and VLAN rule mechanics used here and by offload mode.

## Risks
- The table size and flow indexes assume exactly two rules: VLAN allow at index 0 and drop at index 1.
- Drop counter lifetime spans reconfiguration; setup must not leak or double-destroy it after partial failures.
- If VLAN/QoS becomes zero, cleanup removes the ACL entirely, so callers must recreate it on the next nonzero configuration.
- Error paths must unwind groups and tables in the reverse order to avoid stale steering objects.

## Test/Build Signals
Build requires E-Switch ACL support. Runtime signals include setting and clearing vport VLAN/QoS in legacy mode, observing only matching VLAN traffic pass, verifying drop counters when supported, and repeated reconfiguration without flow group/table leaks.

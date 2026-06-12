# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/egress_ofld.c

## Purpose
This file implements E-Switch offloads-mode egress ACL handling. It creates ACL rules needed for priority-tag popping and optional forward-to-vport behavior used by vport bonding, and manages bounce rules stored per vport.

## Important APIs/Data Structures
- `esw_acl_egress_ofld_setup` creates the egress ACL table, groups, and default rules for VF/SF vports when supported.
- `esw_acl_egress_ofld_cleanup` removes offload egress ACL resources.
- `mlx5_esw_acl_egress_vport_bond` and `mlx5_esw_acl_egress_vport_unbond` switch a passive vport between forwarding to an active vport and normal behavior.
- `esw_acl_egress_ofld_bounce_rule_destroy` and the `bounce_rules` xarray manage indexed bounce rules.
- `vport->egress.offloads.fwd_rule`, `fwd_grp`, and `bounce_grp` hold offloads-specific steering resources.

## Control Flow
Setup exits early when neither forward-to-vport nor priority-tag handling is supported, or when the vport is not a VF/SF. It destroys existing offload rules, computes table size from enabled features, creates the egress ACL table, creates groups, and installs default rules without a forwarding destination.

Rule creation first adds a priority-tag VLAN pop rule when `prio_tag_required` is set; unmatched traffic remains allowed by default. If a forwarding destination is supplied, it then installs a catch-all forward-to-vport rule. Bonding reprograms the active vport without a forwarding rule and the passive vport with a `MLX5_FLOW_DESTINATION_TYPE_VPORT` destination pointing at the active vport.

Cleanup destroys VLAN, forward-to-vport, bounce rules, groups, and the ACL table.

## Dependencies
The file depends on mlx5 E-Switch helpers, vport lookup, flow steering rules/groups, xarray iteration, firmware capabilities such as `prio_tag_required`, and support checks like `mlx5_esw_acl_egress_fwd2vport_supported`.

## Integration Points
Offloads-mode E-Switch setup/teardown calls these APIs for VF/SF vports. Bonding/LAG code calls the vport bond/unbond functions to redirect passive vport egress to the active vport. Shared ACL helper functions provide table and VLAN group/rule creation.

## Risks
- Rule order depends on table indexes: optional priority-tag rule first, optional forward-to-vport rule after it.
- Bond/unbond destroys and recreates rules; failures can leave a vport with only part of the intended ACL behavior.
- Bounce rules are stored in an xarray and must be erased when destroyed to avoid stale handles.
- The code intentionally skips non-VF/SF vports; callers must not expect uplink or host PF ACLs from this path.

## Test/Build Signals
Runtime signals include offloads-mode probe with VF/SF vports, priority-tag traffic arriving untagged after VLAN pop, vport bond failover forwarding passive traffic to the active vport, unbond restoring default behavior, and clean cleanup after repeated bond/unbond cycles.

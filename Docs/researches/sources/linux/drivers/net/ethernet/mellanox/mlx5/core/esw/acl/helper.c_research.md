# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/helper.c

## Purpose
This file provides shared ACL helper routines for mlx5 E-Switch ingress and egress ACL users. It creates vport ACL flow tables, adds/destroys egress VLAN allow rules and groups, and destroys common ingress/egress ACL rules and tables.

## Important APIs/Data Structures
- `esw_acl_table_create` creates an ingress or egress vport flow table in the appropriate E-Switch namespace.
- `esw_egress_acl_vlan_create` installs a VLAN match rule on `outer_headers.cvlan_tag` and `first_vid`.
- `esw_acl_egress_vlan_destroy`, `esw_acl_egress_vlan_grp_create`, and `esw_acl_egress_vlan_grp_destroy` manage the shared egress VLAN rule/group.
- `esw_acl_egress_table_destroy`, `esw_acl_ingress_table_destroy`, and `esw_acl_ingress_allow_rule_destroy` clean common ACL resources.

## Control Flow
`esw_acl_table_create` checks ingress or egress ACL table support, gets the vport root namespace, sets `max_fte`, marks `MLX5_FLOW_TABLE_OTHER_VPORT` for nonzero vports or ECPF, and creates the vport flow table.

`esw_egress_acl_vlan_create` rejects duplicate VLAN rules, allocates a flow spec, sets match criteria/value for C-VLAN tag and VLAN ID, sets the caller-supplied action flags, adds the rule to `vport->egress.acl`, and frees the temporary spec.

`esw_acl_egress_vlan_grp_create` builds a flow group at index 0 matching C-VLAN tag and first VID. Destroy helpers check for null/error handles before deleting flow rules, groups, or tables and clear stored pointers.

## Dependencies
The file depends on mlx5 flow steering APIs, E-Switch capability macros for ingress/egress ACL table support, namespace lookup through `mlx5_get_flow_vport_namespace`, and shared vport ACL fields in `struct mlx5_vport`.

## Integration Points
Legacy and offloads egress ACL files call these helpers for common table, VLAN group, VLAN rule, and table cleanup behavior. Ingress ACL code also uses the table and ingress destroy helpers.

## Risks
- `esw_egress_acl_vlan_create` passes `dest_num` as zero even when `fwd_dest` is non-null; this relies on the caller's action semantics and should be reviewed carefully if forwarding behavior changes.
- Duplicate VLAN rule creation returns `-EEXIST`, so callers must destroy old rules before reconfiguration.
- Namespace lookup or capability failure returns `-EOPNOTSUPP`, and callers must avoid dereferencing `vport->egress.acl` after failed creation.
- Flow group index 0 is reserved for VLAN rules by both legacy and offload users.

## Test/Build Signals
Compile E-Switch ACL users and exercise both legacy and offloads setup paths. Runtime signals include successful ACL table creation per vport, VLAN rule installation/destruction, ingress allow-rule cleanup, and no stale `vport->egress.acl`, `vlan_grp`, or `allowed_vlan` pointers after errors.

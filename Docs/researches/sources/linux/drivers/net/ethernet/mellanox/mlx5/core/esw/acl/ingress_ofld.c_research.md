# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/ingress_ofld.c

## Purpose
This file manages ingress ACL setup for mlx5 E-Switch offloads mode. It programs source-port metadata, optional priority-tag insertion for VF traffic, and uplink drop rules used by offload/LAG handling.

## Important APIs/Data Structures
- `esw_acl_ingress_ofld_setup()` and `esw_acl_ingress_ofld_cleanup()` are the public setup/teardown functions.
- `mlx5_esw_acl_ingress_vport_metadata_update()` recreates rules after a metadata override.
- `mlx5_esw_acl_ingress_vport_drop_rule_create()` and `_destroy()` manage an uplink/source-port drop rule.
- `vport->ingress.offloads` holds flow groups, modify-header object, metadata rule, priority-tag allow rule, and drop rule.
- `esw_acl_ingress_prio_tag_enabled()` gates priority-tag insertion to VF vports when firmware requires it.

## Control Flow
Setup is skipped when neither vport metadata matching nor priority tags are needed. Otherwise the code computes the number of FTEs, creates an ingress ACL table, creates groups in feature-dependent order, and installs rules. Metadata setup allocates a modify-header action that writes source-port metadata to `metadata_reg_c_0`, then adds an all-match allow rule. Priority-tag setup matches untagged packets, pushes VLAN ID 0, and combines metadata modification if present. Drop-rule creation lazily creates the ACL if missing and only destroys it on failure if it was created by that path.

## Dependencies
- Uses common ACL helpers from `helper.h`.
- Uses mlx5 flow tables, groups, modify-header APIs, and vport metadata helpers.
- Depends on capability checks for metadata matching and priority-tag requirements.
- Assumes callers hold RTNL for metadata updates, as documented in the file.

## Integration Points
- Declared by `acl/ofld.h` for offloads mode code and bonding/LAG drop handling.
- Vport metadata updates integrate with representor and offload steering state.
- Drop-rule helpers are used where the offload path needs to block source-port traffic temporarily.

## Risks
- Metadata update destroys rules, changes `vport->metadata`, and then recreates rules; on failure it restores the value but does not recreate the prior rule set in this function.
- Feature-dependent table size must match exactly the groups/rules installed.
- Priority-tag and metadata actions can be combined on the same rule, so modify-header lifetime must outlive the allow rule.
- Drop-rule setup can create ACL state as a side effect, which makes cleanup ownership subtle.

## Test/Build Signals
- Build with `CONFIG_MLX5_ESWITCH` and offloads mode enabled.
- Test metadata matching enabled/disabled, VF priority-tag-required devices, uplink drop-rule create/destroy, and metadata update failure handling.
- Runtime warnings from `esw_warn()` around modify-header allocation and group/rule creation are key diagnostics.

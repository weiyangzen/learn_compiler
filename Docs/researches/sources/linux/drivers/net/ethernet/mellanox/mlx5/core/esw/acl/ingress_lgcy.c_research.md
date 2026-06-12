# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/ingress_lgcy.c

## Purpose
This file builds and tears down ingress ACL rules for mlx5 E-Switch legacy mode vports. It enforces VLAN insertion/checking and spoof-check policy before traffic is allowed from a vport.

## Important APIs/Data Structures
- `esw_acl_ingress_lgcy_setup()` is the main setup/update entry point.
- `esw_acl_ingress_lgcy_cleanup()` removes rules, flow groups, table, and optional drop counter.
- Internal flow groups are stored under `vport->ingress.legacy`: untagged-spoofcheck, untagged-only, spoofcheck-only, and drop groups.
- Runtime rules include `vport->ingress.allow_rule`, `vport->ingress.legacy.drop_rule`, and `drop_counter`.
- Policy inputs come from `vport->info.vlan`, `qos`, `spoofchk`, and `mac`.

## Control Flow
Setup first destroys any existing ingress legacy rules, then creates or reuses a drop counter when supported. If no VLAN, QoS, or spoof-check policy is active, it delegates to full cleanup and exits successfully. Otherwise it creates a four-entry ACL table if needed, creates the ordered groups, builds an allow rule matching CVLAN state and/or source MAC, optionally pushes VLAN tags in VST steering mode, then creates a catch-all drop rule when checking is needed. Any setup error unwinds through `esw_acl_ingress_lgcy_cleanup()`.

## Dependencies
- Uses `helper.h` for ACL table and allow-rule cleanup.
- Uses mlx5 flow-steering APIs: `mlx5_create_flow_group()`, `mlx5_add_flow_rules()`, `mlx5_del_flow_rules()`, `mlx5_fc_create()`, and `mlx5_fc_destroy()`.
- Uses hardware capability checks such as `MLX5_CAP_ESW_INGRESS_ACL()` and `MLX5_CAP_ESW()`.
- Uses Ethernet helpers for source MAC matching.

## Integration Points
- Called by `esw_legacy_vport_acl_setup()` and cleanup in `legacy.c`.
- Vport VLAN and spoof-check setters in legacy mode re-run this setup to update rule state.
- Drop counters are read by `mlx5_esw_query_vport_drop_stats()`.

## Risks
- Group ordering is semantic: the first three groups must precede the drop group so allow rules win before catch-all drop.
- VST behavior depends on firmware capability `vport_cvlan_insert_always`; a wrong branch could admit or drop tagged traffic incorrectly.
- Reconfiguration destroys rules before rebuilding; allocation or firmware failures can leave ACL disabled after cleanup.
- Spoof-check requires a valid vport MAC, but invalid MAC handling is mostly outside this file.

## Test/Build Signals
- Build with legacy E-Switch enabled and ingress ACL flow-counter support.
- Functional checks should toggle VLAN, QoS, spoof-check, and VST steering/non-steering modes.
- Drop stats should increment for traffic rejected by spoof-check or VLAN policy.

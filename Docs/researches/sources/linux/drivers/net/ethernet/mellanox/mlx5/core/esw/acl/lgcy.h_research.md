# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/lgcy.h

## Purpose
This header declares the legacy-mode ACL setup and cleanup API for mlx5 E-Switch ingress and egress paths.

## Important APIs/Data Structures
- `esw_acl_egress_lgcy_setup()` / `_cleanup()` configure legacy egress ACL policy.
- `esw_acl_ingress_lgcy_setup()` / `_cleanup()` configure legacy ingress ACL policy.
- All APIs operate on `struct mlx5_eswitch *` and `struct mlx5_vport *`.

## Control Flow
No control flow is implemented here. Legacy mode setup code calls these functions when enabling vports, changing vport policy, or disabling vports.

## Dependencies
- Includes `eswitch.h` for core eswitch and vport declarations.
- Requires the corresponding ingress and egress legacy C files to be compiled in legacy-capable builds.

## Integration Points
- `legacy.c` uses this header to set up both ingress and egress ACLs through `esw_legacy_vport_acl_setup()`.
- Vport configuration APIs that alter VLAN/spoof-check settings depend on these functions for hardware reprogramming.

## Risks
- The header exposes setup/cleanup symmetry but not ownership details for counters, groups, and rules stored in `struct mlx5_vport`.
- Legacy-only callers must avoid using these APIs in offload mode except through guarded paths.

## Test/Build Signals
- Build coverage should include legacy SR-IOV/E-Switch configurations.
- Runtime validation should include legacy vport enable/disable and ACL policy reconfiguration.

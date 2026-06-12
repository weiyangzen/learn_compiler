# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/ofld.h

## Purpose
This header declares the offload-mode ACL API for mlx5 E-Switch vports, including ingress metadata/drop helpers and egress forwarding/bonding helpers.

## Important APIs/Data Structures
- Egress setup/cleanup: `esw_acl_egress_ofld_setup()`, `esw_acl_egress_ofld_cleanup()`.
- Egress bonding helpers: `mlx5_esw_acl_egress_vport_bond()` and `_unbond()`.
- `mlx5_esw_acl_egress_fwd2vport_supported()` checks offload mode, vport metadata, and firmware forward-to-vport capability.
- Ingress setup/cleanup and metadata/drop-rule APIs are declared under `CONFIG_MLX5_ESWITCH`.
- Non-ESWITCH builds provide no-op or success stubs for ingress drop-rule create/destroy.

## Control Flow
The file has only declarations and a small capability helper. Callers use the capability helper to decide whether egress ACL forward-to-vport features can be programmed.

## Dependencies
- Includes `eswitch.h`.
- Uses `MLX5_CAP_ESW_FLOWTABLE()`, `MLX5_ESWITCH_OFFLOADS`, and `mlx5_eswitch_vport_match_metadata_enabled()`.
- Conditional compilation depends on `CONFIG_MLX5_ESWITCH`.

## Integration Points
- Offloads setup code uses these APIs for vport ACL lifecycle.
- Bonding/LAG code can create egress bounce or ingress drop ACL rules through this contract.
- Metadata update hooks are part of representor/offload steering integration.

## Risks
- Stubbed ingress drop-rule create returns success when `CONFIG_MLX5_ESWITCH` is disabled, so callers must still compile/test real ESWITCH paths.
- Capability helper requires several independent conditions; missing one can lead to unsupported firmware operations.
- Cleanup ownership for bounce/drop rules is split between egress and ingress ACL implementations.

## Test/Build Signals
- Compile both with and without `CONFIG_MLX5_ESWITCH`.
- Exercise offload mode on devices with and without egress ACL forward-to-vport capability.
- Check bonding/unbonding paths for rule lifetime and repeated cleanup safety.

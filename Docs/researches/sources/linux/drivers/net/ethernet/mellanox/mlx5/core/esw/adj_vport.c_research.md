# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/adj_vport.c

## Purpose
This file discovers delegated adjacent VHCAs and represents them as dynamically created mlx5 E-Switch vports. It allows an ECPF/manager device to host representors and ACL namespaces for adjacent functions.

## Important APIs/Data Structures
- `mlx5_esw_adj_vport_modify()` sends `MODIFY_VPORT_STATE` to connect or disconnect ingress/egress/admin state for a vport.
- `mlx5_esw_adjacent_vhcas_setup()` queries delegated VHCAs and creates adjacent vports.
- `mlx5_esw_adjacent_vhcas_cleanup()` destroys all adjacent vports.
- Internal create/destroy helpers issue firmware `CREATE_ESW_VPORT`/`DESTROY_ESW_VPORT`, allocate `struct mlx5_vport`, set `vport->adjacent`, `vhca_id`, and `adj_info`, add ACL namespaces, and add/remove offload representors.

## Control Flow
Setup checks `delegated_vhca_max`, allocates a query buffer sized for all delegated functions, executes `QUERY_DELEGATED_VHCA`, then iterates reported functions. Each function creates a firmware esw vport, allocates a software vport slot at `last_vport_idx`, marks it as VF in the xarray, records RID info, creates ingress/egress ACL namespaces, and adds an offload representor. Cleanup iterates VF vports, filters `vport->adjacent`, removes the representor and ACL namespaces, frees the software vport, decrements `last_vport_idx`, and destroys the firmware vport.

## Dependencies
- Uses mlx5 firmware command layouts and command helpers.
- Integrates with eswitch vport allocation/free, xarray marks, flow-steering ACL namespace add/remove, and offload representor add/remove.
- Depends on `delegated_vhca_max` capability.

## Integration Points
- Offloads/representor initialization can call adjacent setup after normal eswitch setup.
- Devlink port attributes in `devlink_port.c` use `vport->adjacent` and `adj_info` to expose the parent PF/function for adjacent vports.
- ACL code treats adjacent vports as normal vports after namespaces are added.

## Risks
- Cleanup assumes adjacent vports are allocated at the tail and decrements `last_vport_idx`; the comment notes this must change if vport count changes incrementally.
- Setup stops at the first adjacent creation error, leaving any earlier adjacent vports active until cleanup.
- Failure after firmware vport creation must destroy the firmware object to avoid leaks; the function has explicit unwind labels for this.
- `xa_set_mark()` treats adjacent vports as VF-like, which can affect code iterating VF vports.

## Test/Build Signals
- Requires firmware exposing delegated VHCA capabilities.
- Test partial failure during representor add and ACL namespace creation.
- Validate devlink/representor visibility and cleanup after setup failure or eswitch shutdown.

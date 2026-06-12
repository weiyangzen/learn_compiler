# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/devlink_port.c

## Purpose
`devlink_port.c` initializes, registers, unregisters, and exposes devlink ports for mlx5 E-Switch PF, VF, EC VF, and SF vports. It also attaches devlink port function operations and creates devlink rate leaves/resources for E-Switch QoS and SF management.

## Important APIs/Data Structures
- `mlx5_esw_offloads_pf_vf_devlink_port_init()` allocates and initializes PF/VF devlink-port state.
- `mlx5_esw_offloads_sf_devlink_port_init()` initializes SF devlink-port state supplied by the SF manager.
- `mlx5_esw_offloads_devlink_port_register()` registers the devlink port and creates its rate leaf.
- `mlx5_esw_offloads_devlink_port_unregister()` tears down resources, QoS parentage, rate leaf, and devlink registration.
- `mlx5_esw_offloads_devlink_port()` returns the devlink port for a vport.
- Devlink port ops expose port function controls for MAC, RoCE, migration, state, IPsec offload, max IO EQs, and SF deletion where configured.

## Control Flow
PF/VF init first checks whether the vport type is supported, allocates `struct mlx5_devlink_port`, sets PCI PF/VF attrs and switch ID, stores it on the vport, and calls common initialization. SF init sets PCI SF attrs and stores an existing devlink-port object. Registration selects PF/VF or SF ops, computes the devlink port index, registers the port, creates a devlink rate leaf, and optionally registers PF resources for max SFs. Unregister reverses PF resources, QoS parent, rate leaf, and devlink port registration.

## Dependencies
- Includes Linux mlx5 driver headers, `eswitch.h`, and `devlink.h`.
- Depends on devlink core APIs, mlx5 devlink function ops, SF manager helpers, and QoS parent update.
- Adjacent vport identity from `adj_vport.c` changes VF function ID and parent PF number.

## Integration Points
- Offloads representor/vport lifecycle calls init, register, unregister, and cleanup.
- QoS code owns devlink rate leaves and parent updates through this registration path.
- IPsec devlink ops are present under `CONFIG_XFRM_OFFLOAD`.
- SF manager integration is present under `CONFIG_MLX5_SF_MANAGER`.

## Risks
- `mlx5_esw_offloads_devlink_port()` assumes a valid `vport->dl_port`; callers need to ensure init/register lifecycle already happened.
- PF resource registration failure is logged but not fatal after port/rate registration.
- Adjacent vport attribute mapping depends on `adj_info` being set before devlink init.
- Unregister always calls resource unregister on any devlink port; devlink core must tolerate no registered resources.

## Test/Build Signals
- Build with combinations of `CONFIG_XFRM_OFFLOAD` and `CONFIG_MLX5_SF_MANAGER`.
- Runtime test `devlink port show` for PF, VF, EC VF, adjacent VF, and SF vports.
- Validate devlink rate leaf creation and QoS parent clearing on unregister.
- Verify PF `max_SFs` resource appears when SF resources are supported.

# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/ipsec_fs.c

## Purpose
`ipsec_fs.c` adapts mlx5 IPsec flow-steering setup to the E-Switch FDB namespace. It sets IPsec RX/TX table levels, routes RX status-pass traffic back into E-Switch chains, maps IPsec object IDs into metadata register bits, and restores uplink destinations for TC flows after IPsec changes.

## Important APIs/Data Structures
- `mlx5_esw_ipsec_rx_create_attr_set()` fills RX create attributes for FDB crypto ingress tables.
- `mlx5_esw_ipsec_tx_create_attr_set()` fills TX create attributes for FDB crypto egress tables.
- `mlx5_esw_ipsec_rx_status_pass_dest_get()` returns a flow destination to E-Switch chains table 0/1.
- `mlx5_esw_ipsec_rx_setup_modify_header()` allocates an xarray ID and modify-header action writing metadata `reg_c_1`.
- `mlx5_esw_ipsec_rx_rule_add_match_obj()` matches the mapped metadata ID.
- `mlx5_esw_ipsec_rx_id_mapping_remove()` and `_search()` manage/resolve mapped IDs.
- `mlx5_esw_ipsec_restore_dest_uplink()` walks representor TC flows and asks E-Switch restore logic to update destinations.

## Control Flow
RX/TX attr setters just write priority, table levels, and namespace. RX modify-header setup allocates a compact mapped ID in `ipsec_obj_id_map`, writes it into the tunnel metadata bit region of `metadata_reg_c_1`, stores it on the SA entry, and marks the flow action as modify-header. Matching later compares the same shifted mapped ID. Restore walks each loaded representor TC hash table under `CONFIG_MLX5_CLS_ACT`, skips iterator errors, and modifies eligible flow destinations.

## Dependencies
- Includes `fs_core.h`, `eswitch.h`, `en_accel/ipsec.h`, and `esw/ipsec_fs.h`; includes `en/tc_priv.h` when classifier action support is enabled.
- Uses E-Switch chain APIs, metadata bit definitions, xarray allocation, and mlx5 modify-header commands.
- Depends on IPsec SA entry fields such as `ipsec_obj_id`, `rx_mapped_id`, and `ipsec`.

## Integration Points
- mlx5e IPsec acceleration code calls these helpers when operating in E-Switch mode.
- TC offload restore logic integrates through `mlx5_eswitch_restore_ipsec_rule()`.
- The metadata mapping reuses tunnel register bits, so it shares constraints with E-Switch tunnel metadata layout.

## Risks
- `mlx5_esw_ipsec_rx_status_pass_dest_get()` obtains a chains table and returns success unconditionally; callers must handle possible error-pointer table values or this path should be audited.
- ID mapping uses a bounded range `1..ESW_IPSEC_RX_MAPPED_ID_MASK`; exhaustion returns allocation failure.
- Reusing tunnel bits for IPsec requires no overlap with concurrent tunnel metadata expectations.
- Restore walks live TC hash tables and only logs once on destination modification failure.

## Test/Build Signals
- Build with `CONFIG_MLX5_ESWITCH` and with/without `CONFIG_MLX5_CLS_ACT`.
- Test IPsec RX SA setup/teardown and verify mapped ID removal.
- Test RX status pass into E-Switch chains and TC flow destination restoration after IPsec state changes.
- Check warnings `Failed to modify flow dests for IPsec` for restore failures.

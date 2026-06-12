# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_fw.c

## Purpose
`dr_fw.c` builds small firmware-owned flow tables used by SWS as helper destinations. One helper table forces checksum recalculation after TTL modification, and another implements multidestination forwarding through firmware FTEs.

## Important APIs and Data Structures
- `mlx5dr_fw_create_recalc_cs_ft()` creates a terminating FDB table with a modify-header action that adds zero to TTL and forwards to a vport.
- `mlx5dr_fw_destroy_recalc_cs_ft()` tears down the checksum recalculation helper table.
- `mlx5dr_fw_create_md_tbl()` creates a firmware FDB table/group/FTE for multidestination forwarding.
- `mlx5dr_fw_destroy_md_tbl()` deletes the multidestination FTE, flow group, and table.
- `struct mlx5dr_fw_recalc_cs_ft` records helper table ID, group ID, modify-header ID, and RX ICM address.

## Control Flow
Checksum helper creation allocates a terminating FDB table near the maximum level, creates an empty group, allocates a one-action modify header that touches TTL, inserts an FTE that modifies and forwards to the target vport, and returns the table's RX ICM address. Multidestination creation creates a firmware FDB table with reformat/decap flags when required, creates a group, fills FTE action/destination metadata, and programs the FTE. Destroy paths remove objects in reverse order.

## Dependencies
- Includes `linux/types.h` and `dr_types.h`.
- Uses command helpers from `dr_cmd.c` for flow tables, groups, FTEs, and modify headers.
- Depends on domain capability `max_ft_level` and destination hardware info prepared by `dr_action.c`.

## Integration Points
- `dr_domain.c` caches checksum recalculation tables per vport.
- `dr_action.c` uses checksum helper tables for TTL modify workarounds and creates/destroys multidestination helper tables for FDB multi-dest actions.
- Firmware table IDs returned here are wrapped in DR destination-table actions.

## Risks
- Partial creation failures must unwind exactly; leaks here leave firmware flow tables, groups, or modify headers allocated.
- Checksum workaround assumes touching TTL with add-zero triggers firmware checksum recalculation.
- Multidestination table level selection is bounded by both device max level and `MLX5_FT_MAX_MULTIPATH_LEVEL`; wrong level can alter flow priority behavior.

## Test and Build Signals
- Firmware integration tests should create/destroy checksum helper and multidestination tables with and without reformat requirements.
- Failure injection should verify cleanup at each creation stage.
- Build should catch command helper prototype and flow-table type constant drift.

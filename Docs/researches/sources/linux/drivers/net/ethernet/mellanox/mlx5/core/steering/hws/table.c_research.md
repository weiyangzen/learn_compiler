# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/table.c

## Purpose
`table.c` implements HWS flow-table lifecycle and default-miss wiring. It creates mlx5 firmware flow tables for HWS tables, manages shared default FDB miss resources, connects table miss paths to other tables or matcher RTCs, and prevents teardown while matchers or reverse miss references exist.

## Important APIs and Data Structures
- Public lifecycle APIs include `mlx5hws_table_create()`, `mlx5hws_table_destroy()`, `mlx5hws_table_get_id()`, and `mlx5hws_table_set_default_miss()`.
- Firmware table helpers include `mlx5hws_table_create_default_ft()`, `mlx5hws_table_destroy_default_ft()`, `mlx5hws_table_ft_set_default_next_ft()`, `mlx5hws_table_ft_set_next_rtc()`, and `mlx5hws_table_ft_set_next_ft()`.
- Miss update APIs include `mlx5hws_table_connect_to_miss_table()` and `mlx5hws_table_update_connected_miss_tables()`.
- `struct mlx5hws_table` carries context, flow-table ID/type/level/UID, matcher list, list node, and default miss linkage.

## Control Flow
Creation validates HWS support and table type, creates a default firmware flow table under `ctx->ctrl_lock`, obtains default STC resources, initializes matcher/default-miss lists, and links the table into `ctx->tbl_list`. For FDB tables, creation also creates or references a shared last-level default miss table that forwards to the eswitch manager vport, then connects the new table to it. Default miss updates choose between setting a miss flow table or setting RTC IDs to the first matcher in the destination table. Destruction verifies no matchers or inbound default-miss references remain, removes the table from the context list, releases default STCs, destroys the firmware table, and drops the shared default FDB miss reference.

## Dependencies
- Includes `internal.h` for HWS context, command, action, matcher, and logging types.
- Uses `mlx5hws_cmd_flow_table_create()`, `mlx5hws_cmd_flow_table_destroy()`, `mlx5hws_cmd_flow_table_modify()`, and `mlx5hws_cmd_forward_tbl_create()/destroy()`.
- Uses default STC reference helpers `mlx5hws_action_get_default_stc()` and `mlx5hws_action_put_default_stc()`.
- Depends on capability fields such as `fdb_ft.max_level`, `nic_ft.max_level`, `nic_ft.ignore_flow_level_rtc_valid`, and `fdb_dynamic_tunnel`.

## Integration Points
- Matchers attach to `matchers_list`; the first and last matcher determine how miss paths are programmed.
- Rule insertion depends on table-to-RTC wiring so miss traffic enters the first matcher when present.
- Default miss table reference tracking ties source and destination tables through `default_miss.head` and `default_miss.next`.
- Firmware flow-table capabilities such as `reformat_en` and `decap_en` are set here for FDB compatibility.

## Risks
- `hws_table_down_default_fdb_miss_tbl()` assumes a default miss object exists when destroying an FDB table.
- Default miss manipulation must be under `ctx->ctrl_lock`; missed locking can corrupt list links or program stale miss targets.
- Unsupported table types currently map to `-EOPNOTSUPP`; extending beyond FDB requires changes in both type mapping and resource programming.
- If miss-table RTC and next-FT programming partially fails, source tables may have inconsistent miss behavior.

## Test and Build Signals
- Build should verify command attribute fields and table type constants remain in sync with firmware command definitions.
- Functional tests should create/destroy FDB tables, link/unlink default miss tables, add matchers before and after miss linkage, and reject destroy while matchers or inbound miss links exist.
- Capability-matrix tests should cover `ignore_flow_level_rtc_valid` and `fdb_dynamic_tunnel` variants.

# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/table.h

## Purpose
`table.h` defines the HWS table object and table-miss API used by HWS matcher/rule code. It also provides small type-mapping helpers between HWS table types and firmware flow-table types.

## Important APIs and Data Structures
- `struct mlx5hws_default_miss` tracks the table this table misses to and the list of other tables that miss into it.
- `struct mlx5hws_table` stores context, firmware table ID/type, HWS type, level, UID, matcher list, context-list node, and default-miss tracking.
- `mlx5hws_table_get_fw_ft_type()` maps supported HWS table types to firmware table types.
- `mlx5hws_table_get_res_fw_ft_type()` maps FDB resources to RX/TX firmware table types depending on mirror direction.
- Declarations expose default flow-table create/destroy and miss/RTC programming helpers.

## Control Flow
Callers allocate or receive a `mlx5hws_table`, then use the helpers declared here to create the firmware backing table, connect its miss path to another table or matcher RTCs, and reset miss behavior on teardown or unlink. Inline mapping functions are evaluated early in creation paths to reject unsupported table types.

## Dependencies
- Depends on HWS context, table type, matcher list, Linux `list_head`, mlx5 flow steering table constants, and errno values.
- Implementations are in `table.c` and command helpers elsewhere in HWS.

## Integration Points
- Matchers use `matchers_list` to define table ordering and initial RTC targets.
- Context table lists use `tbl_list_node` for ownership and teardown checks.
- Default miss state coordinates table-to-table miss redirection with `mlx5hws_table_set_default_miss()` in `table.c`.

## Risks
- `mlx5hws_table_get_fw_ft_type()` currently supports only `MLX5HWS_TABLE_TYPE_FDB`; new table types need explicit mapping.
- `mlx5hws_table_get_res_fw_ft_type()` returns `0` for non-FDB, which can be ambiguous if callers do not separately validate.
- List-head fields require initialization before list operations; creation code must initialize both matcher and miss heads.

## Test and Build Signals
- Build should catch prototype drift with `table.c`.
- Unit-style coverage can validate type mapping behavior for supported and unsupported table types.
- Integration tests should verify default miss list bookkeeping across create, connect, update, and destroy flows.

# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/fs_dr.h

## Purpose
`fs_dr.h` declares the flow-steering to direct-rule glue structures stored inside generic flow-steering objects. It also exposes the DR command-table provider, support check, and packet reformat ID helper, with stubs when software steering is disabled.

## Important APIs and Data Structures
- `struct mlx5_fs_dr_action` stores a `struct mlx5dr_action *`.
- `struct mlx5_fs_dr_rule` stores the created `mlx5dr_rule`, an array of fs_dr-owned actions, and the action count for cleanup.
- `struct mlx5_fs_dr_domain` stores the DR domain attached to a root namespace.
- `struct mlx5_fs_dr_matcher` stores the DR matcher attached to a flow group.
- `struct mlx5_fs_dr_table` stores the DR table and current miss action attached to a flow table.
- Public helpers under `CONFIG_MLX5_SW_STEERING` are `mlx5_fs_dr_is_supported()`, `mlx5_fs_dr_action_get_pkt_reformat_id()`, and `mlx5_fs_cmd_get_dr_cmds()`.
- Stub helpers return false, `-EOPNOTSUPP`, or NULL when software steering is not built.

## Control Flow
The header has no main runtime logic. Its conditional compilation controls whether callers can obtain a DR backend. With SW steering enabled, calls resolve to `fs_dr.c`; otherwise, callers see safe stubs and should fall back to firmware steering or report unsupported operation.

## Dependencies
It includes `mlx5dr.h` for opaque DR object declarations and action/table/domain API types. It forward declares `mlx5_flow_root_namespace` and `fs_fte` to avoid pulling in the full flow-steering core here. The prototypes reference generic mlx5 flow resource types such as `mlx5_pkt_reformat`, `mlx5_core_dev`, and `mlx5_flow_cmds`, expected to be visible to includers.

## Integration Points
Generic flow-steering structs embed these wrapper structs so `fs_dr.c` can attach DR implementation objects without changing the public DR API. The command-table provider integrates with flow namespace setup. Packet reformat ID lookup lets other flow-steering code obtain hardware reformat IDs from SW-owned resources.

## Risks
The wrappers distinguish fs_dr-created actions from externally owned DR actions. Cleanup code relies on `num_actions` and `dr_actions` being accurate; stale values can leak or double-free actions. The disabled-config stubs must remain behaviorally safe for callers that compile without SW steering. Type visibility is include-order sensitive because several prototype types are not defined in this header.

## Test and Build Signals
Build both with and without `CONFIG_MLX5_SW_STEERING`. Enabled builds should link against `fs_dr.c`; disabled builds should compile callers against stubs and reject DR-only operations cleanly. Runtime signals include proper storage and cleanup of DR domains, tables, matchers, rules, and packet reformat actions in generic flow-steering objects.

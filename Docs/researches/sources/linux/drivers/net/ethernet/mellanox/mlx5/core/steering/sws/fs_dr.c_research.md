# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/fs_dr.c

## Purpose
`fs_dr.c` adapts the mlx5 flow-steering core command interface to software steering direct rules. It implements a `struct mlx5_flow_cmds` backend that creates DR domains, tables, matchers, rules, packet reformat actions, modify-header actions, miss actions, peer domains, and capability reports. Firmware terminal tables are delegated back to the firmware flow-steering command backend.

## Important APIs and Data Structures
- `mlx5_fs_cmd_get_dr_cmds()` returns the DR flow command table.
- `mlx5_fs_dr_is_supported()` delegates support detection to `mlx5dr_is_supported()`.
- `mlx5_fs_dr_action_get_pkt_reformat_id()` extracts packet reformat IDs from SW-owned reformat actions.
- Static command implementations cover flow table create/destroy/modify, flow group create/destroy, FTE create/update/delete, packet reformat alloc/dealloc, modify-header alloc/dealloc, namespace create/destroy, root table update, peer setup, and capabilities.
- Important structs include `mlx5_flow_root_namespace`, `mlx5_flow_table`, `mlx5_flow_group`, `fs_fte`, `mlx5_flow_rule`, `mlx5dr_action`, `mlx5dr_action_dest`, and `mlx5dr_match_parameters`.

## Control Flow
Namespace creation creates an FDB DR domain. Flow-table creation either delegates firmware terminal tables or creates a `mlx5dr_table`, stores it in `ft->fs_dr_table`, sets the table ID, optionally wires the miss action to `next_ft`, and marks `max_fte` as unbounded. Flow groups become DR matchers using the firmware-format match mask.

FTE creation converts a flow-steering entry into ordered DR actions. It first handles ordered packet actions: decap, packet reformat, VLAN pop, modify header, VLAN push, and delayed encap. It then builds terminal destinations, including drop, flow table, firmware table, vport/uplink, flow table number, sampler, range, and multi-destination table. Counter and ASO actions are appended as needed. It then calls `mlx5dr_rule_create()` and stores the created rule plus fs_dr-owned actions on the FTE for later cleanup. FTE update creates the replacement rule first and deletes the old rule second.

## Dependencies
The file includes Linux vport support, `mlx5_core.h`, flow-steering core/command headers, public `mlx5dr.h`, `fs_dr.h`, and `dr_types.h`. It depends on DR domain/table/matcher/rule/action APIs and on firmware flow-steering commands from `mlx5_fs_cmd_get_fw_cmds()` for terminal-table fallback.

## Integration Points
This is the main integration layer between generic mlx5 flow steering and direct-rule software steering. Generic flow tables store DR objects in `fs_dr_*` fields declared in `fs_dr.h`. Packet reformat and modify-header resource allocators store SW-owned DR actions in generic resource objects. Root table updates remain firmware-backed, while most FDB flow rules are handled by DR.

## Risks
Action order is constrained by SW steering and is enforced manually. Multi-destination rules have a fixed local cap of 34 actions. Error paths must destroy only fs_dr-created actions and in reverse order because some actions depend on others. The code mutates `fte->act_dests.action.action` when vport destinations carry a reformat ID. Firmware-owned packet reformats are rejected for SW rules. Match definer create/destroy is unsupported.

## Test and Build Signals
Build signal is successful compilation with `CONFIG_MLX5_SW_STEERING` and all DR APIs available. Runtime tests should create tables, groups, rules, updates, deletes, miss chains, multi-destination rules, vport reformats, counters, ASO flow meters, samplers, range destinations, packet reformats, and modify headers. Error-path tests should force allocation failure and unsupported destination/action types, then verify no leaked DR actions remain.

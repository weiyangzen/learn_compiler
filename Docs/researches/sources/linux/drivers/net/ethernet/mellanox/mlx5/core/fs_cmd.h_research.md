# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fs_cmd.h

## Purpose

This header defines the flow-steering command vtable used by mlx5 root namespaces and declares firmware command helper APIs. It separates flow-steering core policy and object lifetime from the backend that programs firmware, software-managed steering, hardware steering, or stubs.

## Important APIs/Data Structures

- `struct mlx5_flow_cmds` is the central backend interface. It contains callbacks for flow table, flow group, FTE, root table, packet reformat, modify header, namespace peer/mode objects, match definers, and capability queries.
- Flow counter helper declarations cover allocation, bulk allocation, free, single query, bulk query length, and bulk query execution.
- Backend selection APIs are `mlx5_fs_cmd_get_default()` and `mlx5_fs_cmd_get_fw_cmds()`.
- Utility command declarations include `mlx5_fs_cmd_set_l2table_entry_silent()` and `mlx5_fs_cmd_set_tx_flow_table_root()`.
- `mlx5_fs_cmd_is_fw_term_table()` recognizes termination flow tables from table flags.

## Control Flow

The header enables runtime dispatch through function pointers. `fs_core.c` creates a root namespace with a selected `struct mlx5_flow_cmds` backend, then all object creation, updates, deletion, and resource allocation flow through that table. Flow steering mode changes can swap the backend after creating the new namespace backend and destroying the old one.

## Dependencies

It includes `fs_core.h`, so command callbacks can use full flow-steering object types such as `struct mlx5_flow_root_namespace`, `struct mlx5_flow_table`, `struct mlx5_flow_group`, `struct fs_fte`, `struct mlx5_pkt_reformat`, and `struct mlx5_modify_hdr`.

## Integration Points

`fs_cmd.c` implements the firmware and stub backends declared here. `fs_core.c` stores the selected vtable in each root namespace and calls it for every hardware-facing operation. Other steering modes, referenced by `fs_core.c` through DR/HWS command getters, must provide compatible vtables. Counter users call the declared flow counter helpers directly.

## Risks

The vtable is a broad ABI inside the driver. Adding a new callback requires updating every backend, including stubs and non-firmware modes. The inline termination-table helper only checks flags, so callers must ensure the passed flow table pointer is valid and initialized. Because `fs_core.h` is included, this header participates in tight coupling between core object layout and backend command code.

## Test/Build Signals

Build signals include all backends initializing every required callback and all declarations matching implementations. Runtime signals are indirect: successful flow table/group/rule lifecycle in firmware, software-managed, and hardware-steering modes demonstrates that each vtable implementation honors the same contract.

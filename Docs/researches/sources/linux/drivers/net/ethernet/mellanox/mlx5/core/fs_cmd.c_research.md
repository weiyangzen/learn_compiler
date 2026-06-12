# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fs_cmd.c

## Purpose

This file is the firmware-command backend for mlx5 flow steering. It translates software flow-steering objects from `fs_core.c` into mlx5 firmware commands for flow tables, groups, FTEs, counters, packet reformat contexts, modify-header contexts, match definers, root table updates, and selected L2/TX-root operations. It also provides stub commands for table types that do not require firmware ownership.

## Important APIs/Data Structures

- `struct mlx5_flow_cmds` instances `mlx5_flow_cmds` and `mlx5_flow_cmd_stubs` provide the command vtable consumed by root namespaces.
- Flow-table commands include create, destroy, modify, and root update.
- Flow-group commands create/destroy group IDs from firmware.
- FTE commands encode match values, action bits, VLAN push, modify header, packet reformat, crypto, ASO flow meter, destination lists, and counter lists.
- Flow counter helpers are `mlx5_cmd_fc_alloc()`, `mlx5_cmd_fc_bulk_alloc()`, `mlx5_cmd_fc_free()`, `mlx5_cmd_fc_query()`, `mlx5_cmd_fc_bulk_query()`, and `mlx5_cmd_fc_get_bulk_query_out_len()`.
- Resource helpers allocate/deallocate packet reformat and modify-header contexts and create/destroy match definers.

## Control Flow

Root namespaces obtain a command table through `mlx5_fs_cmd_get_default()`, which returns firmware commands for NIC RX/TX, FDB, ACL, sniffer, RDMA, port selection, and RDMA transport table types, otherwise stubs.

Flow table creation asks the flow-table pool for an available size, fills `CREATE_FLOW_TABLE` input including table type, level, vport/other-vport/eswitch owner fields, decap/reformat/termination flags, and miss behavior, then stores firmware table ID and allocated size on success. Destroy returns the pool size. Modify updates miss table ID or LAG demux next-table ID. Root update handles IB/underlay exceptions and shared-FDB LAG peer programming.

FTE create/update funnels through `mlx5_cmd_set_fte()`. It decides whether extended destinations are needed, allocates an input buffer sized for destinations, fills flow context and actions, encodes all rule destinations and counters from child rule nodes, validates counter list size, optionally encodes ASO flow-meter control, and executes `SET_FLOW_TABLE_ENTRY`. Delete sends `DELETE_FLOW_TABLE_ENTRY`.

## Dependencies

The file depends on generated mlx5 IFC field macros, command execution helpers, flow table pool helpers, `fs_core.h` data structures, `fs_cmd.h` declarations, eswitch/LAG helpers for shared FDB roots, and core device capability macros. It uses firmware object commands for match definers and resource context allocation commands for reformat and modify-header objects.

## Integration Points

`fs_core.c` calls this backend through `root->cmds`. Flow counters integrate with counter/statistics code outside this file. Packet reformat and modify-header resources are allocated by exported `fs_core.c` APIs and consumed when FTEs are encoded here. Eswitch offloads use FDB-specific options such as vport destination ownership, encapsulation, termination tables, and extended destinations. Devlink or setup code can use `mlx5_fs_cmd_set_tx_flow_table_root()` and `mlx5_fs_cmd_set_l2table_entry_silent()`.

## Risks

FTE encoding is dense and capability-sensitive. Extended destination support depends on firmware limits for encapsulated uplink destinations; exceeding those limits returns `-EOPNOTSUPP`. Firmware-owned tables cannot use SW-owned modify-header objects. Root FDB updates in shared LAG mode must roll back peers if programming a slave fails. Flow-table pool accounting must stay paired with successful create/destroy. Stub commands intentionally do little, so choosing the wrong backend can make software believe hardware was programmed when it was not.

## Test/Build Signals

Build signals include successful compilation of all generated command layouts and command vtable users. Runtime signals include successful creation/destruction of tables/groups/FTEs, correct flow counter allocation/query/free behavior, packet reformat and modify-header allocation success, match definer IDs returned from general object creation, and root table updates across shared FDB peers. Warnings about unsupported extended destinations, too many modify-header actions, or oversized encap headers indicate capability validation paths.

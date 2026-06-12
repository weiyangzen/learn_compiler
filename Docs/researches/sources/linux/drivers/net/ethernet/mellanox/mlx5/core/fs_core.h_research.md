# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fs_core.h

## Purpose
`fs_core.h` is the central private header for mlx5 flow steering. It defines the in-memory hierarchy used by namespaces, priorities, flow tables, groups, entries, destinations, flow counters, and backend-specific steering objects for firmware, software steering, and hardware steering modes.

## Important APIs/Data Structures
Key constants describe FDB chain/prio limits (`FDB_TC_MAX_CHAIN`, `FDB_TC_MAX_PRIO`, `FDB_TC_LEVELS_PER_PRIO`) and match parameter sizing (`MLX5_ST_SZ_DW_MATCH_PARAM`). `enum fs_node_type`, `enum mlx5_flow_steering_mode`, and `enum mlx5_flow_resource_owner` identify object kind, steering backend, and ownership.

The primary tree object is `struct fs_node`, with child lists, parent/root pointers, a read/write semaphore, refcount, active flag, delete callbacks, and a version counter. `struct mlx5_flow_steering` owns root namespaces for NIC, FDB, sniffer, RDMA, egress, port selection, and per-vport ACL namespaces.

Flow objects include `struct mlx5_flow_table`, `struct mlx5_flow_group`, `struct fs_fte`, `struct mlx5_flow_rule`, and `struct mlx5_flow_handle`. Flow actions and duplicate-match handling are represented by `struct fs_fte_action` and `struct fs_fte_dup`. Counter types are declared through `struct mlx5_fc`, `struct mlx5_fc_bulk`, `struct mlx5_fc_cache`, and `enum mlx5_fc_type`.

The header also declares core lifecycle and helper APIs such as `mlx5_fs_core_alloc()`, `mlx5_fs_core_init()`, `mlx5_fs_core_cleanup()`, `mlx5_init_fc_stats()`, `mlx5_cleanup_fc_stats()`, `mlx5_flow_namespace_set_mode()`, `mlx5_fs_get_capabilities()`, `find_root()`, and `mlx5_fs_get_packet_reformat_id()`.

## Control Flow
Flow steering users build a tree rooted in `mlx5_flow_root_namespace`; namespaces contain priorities, priorities contain namespaces or flow tables, tables contain groups, groups contain FTEs, and FTEs contain destinations. List traversal macros (`fs_for_each_prio`, `fs_for_each_ft`, `fs_for_each_fg`, `fs_for_each_fte`, `fs_for_each_dst`) encode this traversal pattern.

Backend-specific operations are selected through steering mode and union fields embedded in tables, matchers, rules, packet reformat objects, and modify-header objects. Flow tables track forwarding rules via `fwd_rules`, table chaining through the root namespace `chain_lock`, and flow group/FTE hashes through `rhltable` and `rhashtable`.

## Dependencies
The header depends on kernel refcounting, xarray, rhashtable, linked lists, mlx5 public flow-steering definitions, and private steering backends from `steering/sws/fs_dr.h` and `steering/hws/fs_hws.h`.

## Integration Points
This file is included by mlx5 flow steering implementation files and by counter/table pool code. It connects flow steering with firmware command wrappers through `mlx5_flow_cmds`, with firmware/software/hardware steering backends through embedded union members, and with e-switch and RDMA namespace users through the root namespace fields in `mlx5_flow_steering`.

## Risks
The hierarchy is refcounted and lock-protected; misuse of `fs_node.lock`, `chain_lock`, or table locks can corrupt traversal or forwarding chains. Several structures contain backend-specific union members, so consumers must respect `mode` and `owner` before interpreting them. The match parameter size macro assumes a reserved field remains last in the IFC layout.

## Test/Build Signals
Build failures here usually surface as broad mlx5 flow steering compile errors because this header defines many shared private types. Runtime signals include failures creating flow tables/groups/rules, warnings from table chaining, and counter or namespace initialization failures in dependent files.

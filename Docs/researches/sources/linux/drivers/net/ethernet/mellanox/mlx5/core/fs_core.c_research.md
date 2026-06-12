# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fs_core.c

## Purpose

This file is the main mlx5 flow-steering core. It builds flow namespace trees, manages priorities, flow tables, flow groups, flow table entries, flow-rule handles, root-table chaining, auto-grouping, namespace lookup, flow-steering mode selection, and exported resource APIs for modify-header, packet-reformat, match-definer, and underlay QPN operations.

## Important APIs/Data Structures

- The flow tree is built from `struct fs_node` embedded in namespaces, priorities, flow tables, flow groups, FTEs, and flow destination rules.
- Static `init_tree_node` descriptions define NIC RX, NIC TX, RDMA RX/TX, and FDB namespace layouts with capability requirements and level ranges.
- `struct mlx5_flow_root_namespace` stores the root namespace, selected command backend, table type, chain lock, current root flow table, underlay QPN list, and steering mode.
- `struct mlx5_flow_steering` stores all root namespaces, FDB sub-namespaces, vport ACL xarrays, RDMA transport roots, object caches, and default steering mode.
- Public APIs include `mlx5_create_flow_table()`, `mlx5_create_auto_grouped_flow_table()`, `mlx5_create_flow_group()`, `mlx5_add_flow_rules()`, `mlx5_del_flow_rules()`, namespace lookup functions, core alloc/init/cleanup/free functions, and resource allocation wrappers.

## Control Flow

Allocation starts in `mlx5_fs_core_alloc()`: initialize flow-counter stats and flow-table pool, allocate steering state, choose default mode (`smfs`, `hmfs`, or `dmfs`), and create caches for flow groups and FTEs. `mlx5_fs_core_init()` registers the devlink flow-steering-mode parameter and initializes each supported root namespace based on device capabilities. Namespace initialization creates root nodes, recursively expands static tree templates, assigns priority start levels, and creates an anchor table for NIC RX.

Flow table creation locks the root chain, finds the requested priority, adjusts level unless unmanaged, allocates the software table, asks the backend to create hardware state, connects previous tables/root forwarding when managed, and inserts the table sorted by level. Destroy reverses chaining/root-table state and then drops the node reference.

Rule insertion validates match criteria, destinations, and action compatibility. It builds a list of matching flow groups by hash, searches for an existing FTE unless duplicate-match behavior is requested, updates or creates an FTE, auto-creates a group when needed, programs firmware through the root backend, and returns a handle containing rule nodes. Delete locks the FTE, removes all rule nodes in the handle, either deletes the FTE in hardware or modifies it to reflect remaining destinations/counters, then frees the handle.

Cleanup walks each tree recursively, drops nodes through their software/hardware destructors, unregisters devlink params, destroys xarrays, frees caches, destroys the flow-table pool, and cleans flow-counter stats.

## Dependencies

This file depends on core mlx5 capabilities, vport/eswitch helpers, devlink, flow command backends from `fs_cmd.h`, flow table pool helpers, flow-steering tracepoints, DR/HWS backend helpers referenced through command getter/action ID helpers, and Linux primitives including rwsems, mutexes, refcounts, rhashtable/rhltable, xarray, IDA, slab caches, and lists.

## Integration Points

Ethernet, RDMA, eswitch, TC offload, ethtool, sniffer, MACsec/IPsec, and underlay consumers obtain namespaces through `mlx5_get_flow_namespace()`, `mlx5_get_fdb_sub_ns()`, or `mlx5_get_flow_vport_namespace()`, then create tables/groups/rules through the exported APIs. `fs_cmd.c` is the default firmware backend. Eswitch vport ACL namespaces are dynamically added/removed through xarrays. Devlink exposes runtime steering-mode selection, with validation preventing changes while eswitch offloads are active.

## Risks

The tree uses nested rwsems and reference counting; incorrect lock/ref ordering can leak nodes, destroy active hardware objects, or deadlock. Flow-table chaining and root-table updates must remain synchronized with firmware, especially across priority chains and underlay QPNs. Duplicate-match handling keeps a pending duplicate rule in `fte->dup` and commits it only after deleting the active rule, which is subtle. Auto-group sizing can exhaust table entries if group counts or reserved entries are miscomputed. Steering mode changes are only safe at namespace initialization time.

## Test/Build Signals

Build signals include exported flow-steering symbols, devlink parameter registration, and availability of firmware/DR/HWS backend hooks. Runtime signals include successful namespace lookup for supported capabilities, table/group/rule create and destroy tracepoints, flow counter statistics initialization, devlink `flow_steering_mode` validation/get/set behavior, underlay QPN add/remove success, and clean `mlx5_fs_core_cleanup()` without non-empty ACL xarray warnings. Error logs around root table updates, conflicting FTE actions, invalid destinations, or failed auto-group creation are important failure signals.

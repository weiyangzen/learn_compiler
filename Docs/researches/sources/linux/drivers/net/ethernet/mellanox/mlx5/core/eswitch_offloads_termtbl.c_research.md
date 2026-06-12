# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/eswitch_offloads_termtbl.c

## Purpose

This file implements shared eswitch offloads termination tables for mlx5 FDB rules. It is used when an offloaded rule cannot apply all forwarding-side actions directly in the original FDB table, such as VLAN push on RX without native support or uplink hairpin termination. The helper creates a one-entry termination flow table, points selected vport destinations at that table, and installs the terminating action sequence there.

## Important APIs/Data Structures

- `struct mlx5_termtbl_handle` owns one termination flow table, the terminating rule inside it, the normalized `mlx5_flow_act`, the vport destination, a hash-list node, and a manual reference count.
- `mlx5_eswitch_termtbl_required()` decides whether a termination table is needed for a TC offload based on FDB capabilities, skip flags, source/uplink matching, VLAN push support, internal ports, and hairpin destinations.
- `mlx5_eswitch_add_termtbl_rule()` rewrites eligible vport destinations into flow-table destinations and creates the original FDB rule with `FLOW_ACT_IGNORE_FLOW_LEVEL`.
- `mlx5_eswitch_termtbl_put()` releases a cached termination table and destroys its rule/table when the reference count reaches zero.
- The hash key and comparison include action bits, VLAN push data, destination vport/VHCA, and packet reformat content when present.

## Control Flow

The normal call path first asks `mlx5_eswitch_termtbl_required()` whether the rule needs termination indirection. If yes, `mlx5_eswitch_add_termtbl_rule()` moves VLAN push actions out of the original `flow_act` into a temporary termination action and adds forwarding to the actual vport.

For each vport destination, the function adjusts packet reformat state from `attr->dests[]`, then calls `mlx5_eswitch_termtbl_get_create()`. That function locks `esw->offloads.termtbl_mutex`, searches `esw->offloads.termtbl_tbl` for an equivalent handle, increments its refcount when found, or allocates a new handle and calls `mlx5_eswitch_termtbl_create()`. Creation gets the FDB namespace, creates an unmanaged termination table with one FTE, and installs a rule in that table.

After at least one destination has been rewritten to a flow-table destination, the original FDB rule is added with packet reformat cleared and ignore-flow-level enabled. If any part fails, the code moves the actions back, restores vport destinations, releases any termination tables it took, and falls back to adding the original rule directly.

## Dependencies

This file depends on the mlx5 flow steering API from `<linux/mlx5/fs.h>` and local `fs_core.h` for flow table/rule creation. It uses eswitch state from `eswitch.h`, TC offload attribute helpers from `en_tc.h`, kernel hash-list and Jenkins hash helpers, and capability macros such as `MLX5_CAP_ESW_FLOWTABLE_FDB()`.

## Integration Points

The main integration point is the eswitch TC offload path that supplies FDB table, flow spec, eswitch flow attributes, flow actions, and destinations. It also integrates with `fs_core.c` through `mlx5_create_auto_grouped_flow_table()`, `mlx5_add_flow_rules()`, `mlx5_del_flow_rules()`, and `mlx5_destroy_flow_table()`. Cached handles live in `esw->offloads.termtbl_tbl`, so eswitch offload initialization and teardown must initialize and drain that cache correctly.

## Risks

The function mutates caller-owned `flow_act` and `dest[]` while building indirection. Any missed revert path can leave the caller with altered actions or destinations. The hash comparison uses packet reformat memory content rather than just an ID, so changes in reformat object layout or lifetime could affect sharing. Refcount reads after dropping the mutex in `mlx5_eswitch_termtbl_put()` rely on no concurrent user retaining an unreferenced handle. Destination indexing assumes `attr->dests[]` vport order matches the vport destinations encountered in `dest[]`.

## Test/Build Signals

Build coverage requires `CONFIG_MLX5_ESWITCH` and flow-steering symbols used by eswitch offloads. Runtime signals include successful TC offload insertion for VLAN push on RX and hairpin cases that previously required termination indirection. Error logs such as "Failed to create termination table" or "Failed to get termination table" indicate capability, allocation, or firmware command failures. A useful behavioral signal is that fallback to a direct rule still occurs when termination-table setup fails.

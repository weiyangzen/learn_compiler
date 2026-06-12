# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_chains.c

## Purpose
Implements generic mlx5 flow table chains for TC-style chain/priority/level lookup. It lazily creates flow tables, connects them with miss rules, manages chain restore metadata, and tears tables down by reference count.

## Important APIs/Data Structures
Public APIs include capability/range queries, `mlx5_chains_get_table()`, `mlx5_chains_put_table()`, end/global table helpers, chain mapping helpers, create/destroy, set end table, and info printing. `struct mlx5_fs_chains` owns rhashtables for chains and priorities, base namespace/priority/level attributes, default/end flow tables, and optional mapping context. `struct fs_chain` tracks one chain and restore metadata. `struct prio` tracks one `(chain, prio, level)` flow table, miss group/rule, next table, and refcount.

## Control Flow
Create initializes chain and priority rhashtables. `mlx5_chains_get_table()` validates ranges, recursively creates lower levels, locks the chain state, finds or creates the requested priority table, increments its refcount, and returns the flow table. Priority creation inserts the new table into a sorted per-chain list, creates a miss rule to the next level-0 table or end/default table, then rewires previous miss rules to target the new table. Put decrements refcounts, destroys the priority when zero, and recursively releases lower levels. Chain restore creation maps chain IDs and creates modify-header/restore rules when needed.

## Dependencies
Depends on mlx5 flow table/group/rule APIs, rhashtable, mapping contexts, TC register mappings, eswitch restore rules, flow table pool sizing, and mlx5 namespace helpers for FDB and NIC RX/KERNEL namespaces.

## Integration Points
Used by TC offload and eswitch/NIC flow steering paths that need chain/prio semantics over mlx5 flow tables. Restore metadata integrates with datapath mapping so packets reaching the end table can be associated back to software chain IDs.

## Risks
Miss-rule rewiring is order-sensitive; failure must delete newly-added miss rules without breaking existing links. Refcounting is nested because levels below the requested level are auto-created. Chain mapping has a special case for `MLX5_FS_DEFAULT_FLOW_TAG`. Range behavior changes with flags such as ignore-flow-level support, so callers must honor capability queries.

## Test/Build Signals
Requires `CONFIG_MLX5_CLS_ACT` for the real implementation. Test table creation/destruction for multiple chains, priorities, and levels; global table creation only with ignore-flow-level; restore mapping add/remove; failure rollback during group/rule creation; and miss-rule connectivity after inserting or deleting intermediate priorities.

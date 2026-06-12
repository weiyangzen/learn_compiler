# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/indir_table.c

## Purpose
`indir_table.c` implements per-destination-vport indirect FDB tables used by TC offload flows that need source rewrite and optional decap recirculation from uplink to VF/SF vports.

## Important APIs/Data Structures
- `mlx5_esw_indir_table_init()` and `_destroy()` allocate the global indirect table container.
- `mlx5_esw_indir_table_needed()` decides when a flow should use an indirect table.
- `mlx5_esw_indir_table_get()` returns or creates the per-vport indirect flow table and increments forward or recirculation references.
- `mlx5_esw_indir_table_put()` drops references and destroys the entry when unused.
- `struct mlx5_esw_indir_table_entry` stores the unmanaged flow table, recirc/fwd groups, fwd rule, recirc rule, fwd refcount, and vport.
- `struct mlx5_esw_indir_table_rule` stores the recirculation rule handle, modify-header object, and refcount.

## Control Flow
Callers check `mlx5_esw_indir_table_needed()` for uplink-to-local VF/SF source-rewrite flows. `get()` locks the table, looks up an entry by vport, increments the appropriate reference or creates a new unmanaged FDB table with two slots. Creation builds a recirculation group, optionally creates a recirculation rule that rewrites source-port/tunnel metadata and forwards to chains table 0/1, then creates a final forwarding group/rule to the destination vport. `put()` decrements the forward refcount or recirc rule refcount, destroys the recirc rule when its refcount reaches zero, and removes the whole table entry when neither forward nor recirc references remain.

## Dependencies
- Includes mlx5 driver, vport, flow steering, TC, chains, and modify-header headers.
- Depends on `esw_chains()`, `mlx5_chains_get_table()`, `mlx5e_tc_match_to_reg_set()`, `mlx5e_mod_hdr_dealloc()`, and vport metadata helpers.
- Requires `CONFIG_MLX5_CLS_ACT`; otherwise the header provides stubs.

## Integration Points
- TC flower offload paths use this when source rewrite and decap vport metadata require an intermediate unmanaged table.
- Recirculation forwards to the E-Switch chains table at chain 0, prio 1, level 0.
- Destination vport forwarding sets `MLX5_FLOW_DEST_VPORT_VHCA_ID` with the local device VHCA ID.

## Risks
- The hash key is `vport << 16`; lookup still checks `e->vport`, but the key choice leaves unused bits and should remain consistent with hash insert/lookup.
- Recirc rule lifetime and chains table references must stay balanced; missing `put()` leaks chains tables and modify headers.
- Forward reference is an `int` rather than `refcount_t`, so misuse by callers could underflow.
- The indirect table is unmanaged and fixed at two FTEs; adding more rules requires changing group indexes and size constants.

## Test/Build Signals
- Build under `CONFIG_MLX5_CLS_ACT`.
- Exercise TC offload uplink-to-VF/SF source rewrite flows with and without tunnel decap.
- Validate reference reuse by installing multiple flows to the same vport and removing them in different orders.
- Watch for warnings `Failed to create indirection table` and for leaked flow tables in teardown diagnostics.

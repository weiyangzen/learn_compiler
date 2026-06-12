# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/vporttbl.c

## Purpose

`vporttbl.c` implements a small, refcounted cache of per-vport FDB flow tables used by eswitch offloads. These tables are keyed by chain, priority, destination vport, local VHCA id, and an `esw_vport_tbl_namespace` pointer. The cache prevents duplicate flow-table creation for split and forwarding paths that need the same per-vport table.

The file is scoped to table acquisition and release. It does not program flow rules into the tables; callers receive a `struct mlx5_flow_table *` and later return it when their rule no longer needs the table.

## Important APIs/Data Structures

- `struct mlx5_vport_key` is the packed hash key. It contains `chain`, `prio`, `vport`, `vhca_id`, and `vport_ns`. Packing is required so the `jhash()` input is stable and has no padding bytes.
- `struct mlx5_vport_table` stores the hash node, created FDB table, reference count in `num_rules`, and the key.
- `mlx5_esw_vporttbl_get()` returns an existing flow table or creates a new one and inserts it into `esw->fdb_table.offloads.vports.table`.
- `mlx5_esw_vporttbl_put()` decrements the table reference count and destroys/removes the table when the count reaches zero.
- `esw_vport_tbl_create()` builds an auto-grouped FDB table using namespace-provided `max_fte`, optional `max_num_groups`, flags, and `FDB_PER_VPORT` priority.

## Control Flow

`mlx5_esw_vporttbl_get()` locks `esw->fdb_table.offloads.vports.lock`, updates namespace flags for encap/decap if eswitch encap mode is enabled, hashes the caller-provided attributes into a key, and looks for an existing table. On hit, it increments `num_rules` and returns the existing FDB table. On miss, it allocates a `mlx5_vport_table`, obtains the FDB namespace with `mlx5_get_flow_namespace()`, creates the auto-grouped flow table, seeds `num_rules` to one, stores the key, and adds the entry to the hash table.

`mlx5_esw_vporttbl_put()` repeats the same key construction under the same mutex, finds the cache entry, and decrements `num_rules`. If the entry is absent or still referenced, it exits. When the count reaches zero it removes the hash entry, destroys the firmware flow table, and frees the cache object.

## Dependencies

The implementation depends on `eswitch.h` for `struct mlx5_eswitch`, `struct mlx5_vport_tbl_attr`, and `struct esw_vport_tbl_namespace`. It relies on the mlx5 flow-steering API, including `mlx5_get_flow_namespace()`, `mlx5_create_auto_grouped_flow_table()`, and `mlx5_destroy_flow_table()`. It uses Linux hash-table helpers, `jhash()`, mutexes, and kernel allocation helpers such as `kzalloc_obj()`.

## Integration Points

This cache is used by `eswitch_offloads.c` when split rules or forwarding rules require per-vport mirror tables. The namespace object controls capacity and tunnel flags, while the eswitch offloads state owns the hash table and lock. The table key includes `MLX5_CAP_GEN(esw->dev, vhca_id)`, making cache entries local to a device/VHCA even if chain, priority, and vport numbers overlap.

## Risks

- The key includes the raw `vport_ns` pointer, so logically identical namespace values are treated as different keys if the pointer differs.
- `esw_vport_tbl_init()` mutates `attr->vport_ns->flags` on every get and put. If a namespace object is shared across contexts with different encap expectations, flags can persist beyond a single request.
- Missing or imbalanced `mlx5_esw_vporttbl_put()` calls leak flow tables; excess puts can silently skip if no entry is found.
- The caller contract says lookup must be under `vports.lock`; both exported functions obey this, but direct internal reuse would need to preserve that rule.

## Test/Build Signals

Build coverage should compile with eswitch offloads enabled and flow-steering support present. Runtime signals include successful creation and destruction of per-vport FDB tables during TC split-rule setup and teardown. Useful fault-injection points are allocation failure, missing FDB namespace, flow-table creation failure, repeated gets for the same key, and puts that drop the last reference.

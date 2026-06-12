# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rep/neigh.h

## Purpose
Declares representor neighbour tracking APIs used by TC tunnel encapsulation offload.

## Important APIs/Data Structures
Under `CONFIG_MLX5_CLS_ACT`, declares init/cleanup, neighbour entry lookup/create/release, and queue-neighbour-stats-work APIs. The key types are `struct mlx5e_neigh`, `struct mlx5e_neigh_hash_entry`, `struct mlx5e_priv`, and `struct mlx5e_rep_priv`.

## Control Flow
TC encap attach code looks up or creates a neighbour entry, links encapsulations to it, and later releases it. Netevent-driven implementation updates flows and queues stats work.

## Dependencies
Includes `en.h` and `en_rep.h`. Real implementation depends on neighbour event infrastructure and TC encapsulation structures.

## Integration Points
Directly included by `rep/tc.c`, which uses the API to bind encap entries to neighbour reachability updates.

## Risks
Stub implementations only cover init/cleanup when cls_act is disabled; other APIs are unavailable in that configuration, so callers must be compiled under the same guard. Lookup returns a held reference that must be released.

## Test/Build Signals
Build both cls_act-enabled and disabled configurations. Runtime tests should confirm lookup/create/release reference handling and stats work scheduling.

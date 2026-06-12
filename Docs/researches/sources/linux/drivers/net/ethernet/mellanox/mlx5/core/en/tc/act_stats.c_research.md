# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act_stats.c

## Purpose
Manages per-action TC statistics handles for mlx5e offloaded actions, mapping flow action cookies/IDs to hardware counters.

## Important APIs and Data Structures
Defines private `struct mlx5e_tc_act_stats_handle` and `struct mlx5e_tc_act_stats` with an rhashtable of action counters. Exports create/free routines declared in `act_stats.h` and internal helpers for allocating, looking up, updating, and releasing per-action counter state.

## Control Flow
Creation initializes the rhashtable. Counter allocation creates mlx5 flow counters and inserts them into the hash table keyed by action identity. Stats queries read cached hardware counters and accumulate bytes, packets, drops, and last-use information. Free tears down the table and counters.

## Dependencies
Includes Linux rhashtable and flow offload headers, `en/tc_priv.h`, `act_stats.h`, and `en/fs.h`. Depends on mlx5 flow counter create/query/destroy helpers and TC action stats data.

## Integration Points
Used by TC offload code when individual actions need statistics separate from the main flow counter. Police/meter and branch actions can consume these counters through shared flow attributes.

## Risks
Hash key uniqueness and counter lifetime must match flow action lifetime. Cached counter reads can lag hardware. Missing cleanup can leak hardware flow counters.

## Test/Build Signals
Build validates rhashtable params and flow counter APIs. Runtime signals include TC action stats reporting through `tc -s`, counter creation/destruction around rule add/delete, and no rhashtable leaks on cleanup.

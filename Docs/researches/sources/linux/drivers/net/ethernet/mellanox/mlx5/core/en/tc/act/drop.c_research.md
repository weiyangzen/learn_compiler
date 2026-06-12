# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/drop.c

## Purpose
Implements the TC drop action adapter.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_drop` with `parse_action` and `is_terminating_action = true`. Parsing sets `MLX5_FLOW_CONTEXT_ACTION_DROP` on `struct mlx5_flow_attr`.

## Control Flow
The generic parser calls `tc_act_parse_drop`, which marks the rule to drop matching packets and terminates the action chain.

## Dependencies
Includes `act.h` and `en/tc_priv.h`. It relies on shared mlx5 flow action bits.

## Integration Points
Registered in FDB and NIC action tables. Later rule insertion code interprets the drop action bit and may attach counters when other features request statistics.

## Risks
Drop is simple, but ordering matters because actions after a terminating drop should not be treated as executable. Interaction with police/post-meter drop counters is handled elsewhere.

## Test/Build Signals
Build checks the action vtable. Runtime signals include TC drop filters offloading and matching packets being discarded by hardware.

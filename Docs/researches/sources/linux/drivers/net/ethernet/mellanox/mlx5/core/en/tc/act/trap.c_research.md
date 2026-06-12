# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/trap.c

## Purpose
Implements TC trap action parsing for steering packets to the eswitch slow path.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_trap`. Parsing sets forward destination action and assigns `attr->dest_ft` to `mlx5_eswitch_get_slow_fdb`.

## Control Flow
The parser converts a trap action into a forward-to-slow-FDB destination. Unlike drop/redirect, the action object does not mark itself terminating here.

## Dependencies
Includes `act.h`, `en/tc_priv.h`, and `eswitch.h`. Depends on eswitch slow FDB availability.

## Integration Points
Registered in FDB and NIC action tables where trap is supported. Later rule insertion uses `dest_ft` as the forwarding target.

## Risks
If the slow FDB is unavailable or wrong for the namespace, trapped packets may not reach software. Action ordering with other forwarding actions must be validated by higher-level parser logic.

## Test/Build Signals
Build requires eswitch slow-FDB helper. Runtime signals include TC trap offloads forwarding matching packets to software/slow path.

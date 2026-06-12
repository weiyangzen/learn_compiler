# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/accept.c

## Purpose
Implements the TC accept action adapter for mlx5e flow offload.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_accept` with a `parse_action` hook and `is_terminating_action = true`. The parser updates `struct mlx5_flow_attr` by adding `MLX5_FLOW_CONTEXT_ACTION_FWD_DEST` and `MLX5_ATTR_FLAG_ACCEPT`.

## Control Flow
When the generic action dispatcher encounters accept, it calls `tc_act_parse_accept`, which marks the rule as forwarding to a destination and accepted, then stops further terminating action parsing.

## Dependencies
Includes `act.h` and `en/tc_priv.h`. It relies on the shared `mlx5e_tc_act_parse_state` and `mlx5_flow_attr` contracts.

## Integration Points
Registered through `act.c` for supported flow namespaces. The resulting accept flag is consumed later by TC rule construction and offload logic.

## Risks
The action is intentionally small; the main risk is semantic ordering with other terminating actions. Misclassification as non-terminating would allow invalid action chains.

## Test/Build Signals
Build verifies the `mlx5e_tc_act` initializer. Runtime signals are TC filters with accept actions offloading into forward-destination rules and rejecting invalid action combinations in higher-level parsing.

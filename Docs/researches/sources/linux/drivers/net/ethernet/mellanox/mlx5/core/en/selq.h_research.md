# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/selq.h

## Purpose
Declares the mlx5e queue selection state object and helpers used by TX queue mapping.

## Important APIs and Data Structures
Defines opaque `struct mlx5e_selq_params` and public `struct mlx5e_selq`, which stores RCU active parameters, standby parameters, a state lock pointer, and a prepared flag. Declares lifecycle and update helpers plus `mlx5e_select_queue`. Inline helpers normalize TX queue indexes for regular and HTB layouts.

## Control Flow
The header establishes a two-phase update model: prepare a standby state while holding the state lock, then apply it atomically through RCU or cancel it. Inline queue normalization repeatedly folds queue indexes into the channel range.

## Dependencies
Includes `linux/kernel.h` and forward-declares mlx5e params, net_device, and sk_buff. Runtime consumers depend on RCU-safe access in `selq.c`.

## Integration Points
Included by mlx5e netdev and profile code that initializes queue selection and by queue-selection callback registration. HTB and PTP code interact through the declared prepare/query helpers.

## Risks
Callers must respect the prepare/apply/cancel protocol and lock requirements. Incorrect `num_channels` passed to inline helpers would produce invalid modulo behavior.

## Test/Build Signals
Compile-time checks cover prototypes and inline users. Runtime signals include stable queue selection during reconfiguration and expected TX queue numbers for normal, HTB, and PTP traffic.

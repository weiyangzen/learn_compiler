# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/trap.h

## Purpose
Declares the mlx5e trap queue context and devlink trap control APIs.

## Important APIs/Data Structures
`struct mlx5e_trap` contains datapath objects `mlx5e_rq`, `mlx5e_tir`, `napi_struct`, DMA device, netdev, mkey, and channel stats, plus control objects `mlx5e_priv`, core device, channel state bitmap, RX params, and RQ params.

Exported functions close and deactivate the trap queue, handle a devlink trap event, and apply all supported traps for enable/disable transitions.

## Control Flow
Trap setup code allocates and fills this context, opens the RQ/CQ, creates a TIR, enables NAPI, and stores the pointer in `priv->en_trap`. Event handling code uses the declarations here to update trap state from devlink actions. Teardown deactivates NAPI/RQ and destroys the TIR and queue resources.

## Dependencies
Includes mlx5e core definitions and devlink support. The structure embeds mlx5e RQ/TIR/params types, so it is closely coupled to RX resource layout.

## Integration Points
Used by `trap.c` and by interface open/close paths that apply trap configuration. Flow-steering trap rule helpers use the TIR number stored in the trap context.

## Risks
Because the structure embeds live datapath resources, it must not be copied and must be destroyed only after deactivation. `priv->en_trap` users need to check lifetime around interface state changes.

## Test/Build Signals
Build checks validate embedded type availability. Runtime signals are successful trap queue activation/deactivation and devlink trap action application.

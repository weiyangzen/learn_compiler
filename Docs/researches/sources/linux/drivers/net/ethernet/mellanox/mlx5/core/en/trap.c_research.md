# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/trap.c

## Purpose
Implements mlx5e devlink trap queue handling. It creates a dedicated receive queue and direct TIR for trapped packets, polls that queue with NAPI, attaches or removes trap steering rules for supported trap IDs, and applies stored devlink trap actions when the interface opens or trap configuration changes.

## Important APIs/Data Structures
Public APIs are `mlx5e_close_trap`, `mlx5e_deactivate_trap`, `mlx5e_handle_trap_event`, and `mlx5e_apply_traps`. Internal helpers initialize/open/close the trap RQ, build trap parameters, create a direct RQ TIR, activate/deactivate NAPI, and add/delete the trap queue.

The supported trap IDs in this file are `DEVLINK_TRAP_GENERIC_ID_INGRESS_VLAN_FILTER` and `DEVLINK_TRAP_GENERIC_ID_DMAC_FILTER`.

## Control Flow
When a trap action changes to `TRAP`, the code opens the trap queue if needed, activates it, creates a direct inline TIR pointing at the trap RQ, and installs VLAN or DMAC trap rules using the flow-steering helpers. When action changes to `DROP`, it removes the corresponding rule and closes the trap queue if no devlink traps remain active.

Trap NAPI polls the trap RX CQ, reposts receive WQEs, completes NAPI when idle, and arms the CQ. `mlx5e_handle_trap_event` ignores changes while the interface is closed, otherwise serializes with `netdev_lock`. `mlx5e_apply_traps` iterates supported traps and applies current devlink actions.

## Dependencies
Depends on mlx5e RX/CQ/RQ helpers, TIR builder API, params setup, devlink trap action queries, trap steering helpers in flow-steering code, NAPI, and the netdev opened state.

## Integration Points
`priv->en_trap` stores the active trap queue. Flow-steering code installs VLAN and MAC trap rules using the trap TIR number. Devlink core stores the desired action, and interface open paths can call `mlx5e_apply_traps` to reapply it.

## Risks
Trap queue lifetime is tied to active devlink trap count and interface state; mismatched open/close can leak NAPI, RQ, CQ, or TIR resources. Only two trap IDs are recognized. NAPI polling uses normal RX CQ and WQE reposting paths, so RX datapath regressions can affect trapped packets.

## Test/Build Signals
Runtime tests should toggle ingress VLAN filter and DMAC filter devlink trap actions between trap and drop, verify queue creation and removal, bring the interface down/up with trap configuration preserved, and confirm trapped packets are received through the dedicated RQ. Build signals include TIR and RX helper prototypes.

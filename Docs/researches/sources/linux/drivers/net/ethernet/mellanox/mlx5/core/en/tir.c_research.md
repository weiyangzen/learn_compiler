# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tir.c

## Purpose
Implements a builder and lifecycle helpers for mlx5e TIRs, the hardware Transport Interface Receive objects that steer received traffic to RQs/RQTs with optional RSS, packet merge/LRO, self-loopback blocking, and TLS behavior.

## Important APIs/Data Structures
`struct mlx5e_tir_builder` owns the create/modify command input buffer and a `modify` mode flag. Public builder functions allocate, free, clear, and populate inline/direct, RQT, packet-merge, RSS, direct, self-loopback block, and TLS fields. Lifecycle APIs are `mlx5e_tir_init`, `mlx5e_tir_destroy`, and `mlx5e_tir_modify`.

`mlx5e_hfunc_to_hw` maps Linux RSS hash functions to mlx5 hardware constants. `mlx5e_tir_context_self_lb_block` centralizes unicast/multicast self-loopback flags.

## Control Flow
Callers allocate a builder in create or modify mode, call one or more build helpers, then create or modify a TIR. Create helpers set transport domain, dispatch type, inline RQN or indirect RQT, tunneled-offload enable, RSS fields, or TLS state. Modify helpers set bitmask fields for packet merge, hash, or self-loopback updates. `mlx5e_tir_init` creates the hardware TIR and optionally registers it in the transport-domain TIR list. Destroy removes registered TIRs from the list and destroys the hardware object.

## Dependencies
Depends on mlx5 transobj commands, mlx5e params, RSS constants, packet merge parameters, and the mlx5e hardware object registry under `mdev->mlx5e_res.hw_objs`.

## Integration Points
Trap queues, regular RX channels, RSS contexts, TLS receive offload, and packet-merge configuration use these helpers to create or update TIRs. The list registration lets broader resource-management code iterate TIR objects belonging to a transport domain.

## Risks
Builder mode matters: several create-only helpers warn when used for modify, while modify-capable helpers must set the correct bitmask or firmware will ignore changes. RSS key length is copied using the hardware field size. List deletion relies on initialized list state and locking around the transport-domain list.

## Test/Build Signals
Build signals include mlx5 command structure compatibility. Runtime tests should cover direct/inline TIR creation, indirect RSS TIR creation, RSS hash updates, LRO packet merge configuration, self-loopback block changes, TLS TIR creation, and destroy of registered and unregistered TIRs.

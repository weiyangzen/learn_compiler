# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mark.c

## Purpose
Implements TC mark action offload for mlx5e NIC flow tags.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_mark`. Validation checks that `act->mark` fits `MLX5E_TC_FLOW_ID_MASK`. Parsing writes the mark into `attr->nic_attr->flow_tag` and sets forward destination action.

## Control Flow
The parser first rejects marks wider than the supported 16-bit flow ID mask. Accepted marks are stored as the NIC flow tag for later rule creation.

## Dependencies
Includes `act.h` and `en_tc.h`. Depends on NIC attribute allocation and mlx5e flow tag limits.

## Integration Points
Registered for NIC action parsing. The flow tag is later reported on matching packets by hardware/NIC receive processing.

## Risks
Accepting oversized marks would truncate or collide flow identifiers. The action assumes `nic_attr` is valid for the namespace where the action is registered.

## Test/Build Signals
Build validates mark constants. Runtime signals include TC skbedit mark offload, extack rejection of oversized marks, and expected mark delivery on received packets.

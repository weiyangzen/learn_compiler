# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mirred_nic.c

## Purpose
Implements NIC-namespace redirect handling for same-hardware hairpin forwarding.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_mirred_nic`. Validation accepts only `FLOW_ACTION_REDIRECT` to a netdev with matching mlx5e operations and same hardware device. Parsing stores the target ifindex, sets the flow `HAIRPIN` flag, and marks forward destination.

## Control Flow
The generic parser calls `can_offload`; unsupported actions or devices on different hardware are rejected with extack and warning. Accepted redirects are converted into a hairpin flow attribute for later setup.

## Dependencies
Includes `act.h` and `en/tc_priv.h`. Depends on `mlx5e_same_hw_devs`, flow flags, and NIC parse attributes.

## Integration Points
Registered in the NIC action table for redirect. Later hairpin setup consumes the stored ifindex and `HAIRPIN` flow flag.

## Risks
Hardware identity checks are essential; accepting a different device would create invalid hairpin steering. Only the first mirred ifindex is populated, so multi-output semantics are not represented here.

## Test/Build Signals
Build checks same-hardware helper availability. Runtime signals include NIC redirect offload between compatible mlx5 netdevs and rejection when devices are unrelated.

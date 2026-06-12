# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mpls.c

## Purpose
Implements MPLS push and pop action handling for mlx5e TC offload.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_mpls_push` and `mlx5e_tc_act_mpls_pop`. Helpers validate MPLS action compatibility, store MPLS push parameters in parse state, and mark L3-to-L2 decap or MPLS pop state for later actions.

## Control Flow
Push parsing records label/protocol information and requires later mirred output through a bareudp device. Pop parsing validates protocol and updates flow flags/state so VLAN ETH push and forwarding actions can complete the transformation.

## Dependencies
Includes bareudp support, `act.h`, and `en/tc_priv.h`. It depends on flow action MPLS fields, parse-state flags, and later mirred/VLAN handling.

## Integration Points
Composes with `mirred.c` and VLAN ETH push/pop logic. The action itself mostly records intent; later forwarding action consumes MPLS push state or validates MPLS pop completion.

## Risks
MPLS support is constrained to specific action sequences. If parse-state flags are not cleared after consumption, subsequent outputs could inherit stale MPLS metadata. Bareudp enforcement is required for supported encapsulation.

## Test/Build Signals
Build requires bareudp and TC MPLS action definitions. Runtime signals include accepted MPLS push through bareudp, MPLS pop with VLAN ETH push, and extack rejection for unsupported sequences.

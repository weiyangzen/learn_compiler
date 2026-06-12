# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/csum.c

## Purpose
Implements TC checksum-update action validation and parsing for mlx5e offload.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_csum`. Static helpers validate that requested checksum update flags and existing action bits are supported. The parser sets checksum-related flow attribute action bits after validation.

## Control Flow
`can_offload` checks the flow action update flags against mlx5 capabilities and unsupported combinations, reporting extack errors when needed. `parse_action` records the checksum action in `struct mlx5_flow_attr` so later rule construction applies the hardware operation.

## Dependencies
Includes Linux `tc_csum.h`, `act.h`, and `en/tc_priv.h`. Depends on flow action checksum flags, mlx5 action bit definitions, and extack reporting.

## Integration Points
Available through the action dispatch table for namespaces that support checksum updates. It commonly composes with pedit or encapsulation actions that require checksum correction.

## Risks
Checksum support is protocol- and capability-sensitive; accepting unsupported update flags can create incorrect packets in hardware. It must also avoid conflicts with actions that already imply incompatible packet modifications.

## Test/Build Signals
Build validates checksum flag definitions. Runtime signals include offloaded TC rules with `csum` action, expected extack rejection for unsupported flags, and packet checksum correctness after pedit/encap combinations.

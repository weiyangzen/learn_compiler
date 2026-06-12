# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/act.h

## Purpose
Defines the shared TC action parsing interface for mlx5e offload action modules.

## Important APIs and Data Structures
Defines `struct mlx5e_tc_act_parse_state`, which carries parser-wide state such as extack, flow pointer, flow action list, CT private data, encapsulation/MPLS/VLAN flags, interface tracking, and pedit header actions. Defines `struct mlx5e_tc_act_branch_ctrl` for branch actions and `struct mlx5e_tc_act`, a hook table for `can_offload`, `parse_action`, `post_parse`, multi-table classification, missability, and termination status. Declares extern action instances and `mlx5e_tc_act_get`.

## Control Flow
Parser code obtains a `struct mlx5e_tc_act` from `act.c`, optionally runs `can_offload`, calls `parse_action`, then runs `post_parse` after all actions. Hook booleans drive multi-table splitting, miss handling, and termination validation.

## Dependencies
Includes pedit, flow offload, netlink, eswitch, and local `pedit.h`. It references `mlx5e_tc_flow`, `mlx5_flow_attr`, and Linux flow action structures.

## Integration Points
All files under `tc/act/` include this header to implement a common vtable. Higher-level TC parsing and offload code uses the parse state and action hooks to translate Linux flow rules into mlx5 attributes.

## Risks
The parse state is mutable across action handlers, so ordering assumptions are important. New fields or hooks must preserve existing action interactions such as tunnel followed by mirred, VLAN pop/push rewrite, and CT post-parse.

## Test/Build Signals
Compile-time signals include all action modules matching the hook prototypes. Runtime signals are successful parsing of multi-action TC filters and correct extack failures for unsupported combinations.

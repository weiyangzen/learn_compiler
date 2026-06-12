# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/act.c

## Purpose
Provides the central lookup table mapping Linux `FLOW_ACTION_*` IDs to mlx5e TC action handlers for FDB and NIC namespaces.

## Important APIs and Data Structures
Defines static arrays `tc_acts_fdb` and `tc_acts_nic`, each indexed by flow action ID and pointing at `struct mlx5e_tc_act` implementations. Exports `mlx5e_tc_act_get(enum flow_action_id act_id, enum mlx5_flow_namespace_type ns_type)`.

## Control Flow
The lookup helper checks the namespace and returns the action vtable for the requested action ID, or `NULL` when unsupported. FDB supports switching, tunnel, CT, VLAN/MPLS, police, sample, and related actions; NIC supports a narrower set such as drop, trap, mark, goto, csum, pedit, VLAN, redirect, CT, ptype, and police.

## Dependencies
Includes `act.h`, `en/tc/post_act.h`, `en/tc_priv.h`, and `mlx5_core.h`. It depends on all extern action definitions declared by `act.h`.

## Integration Points
The TC parser uses this file as the dispatch layer before calling action-specific validation and parsing hooks. Namespace-specific support controls what can be offloaded on eswitch FDB versus NIC RX paths.

## Risks
Array index correctness depends on `NUM_FLOW_ACTIONS` and flow action enum values. Missing entries silently mean unsupported actions. Adding a new action requires updating `act.h`, its implementation, and the correct namespace table.

## Test/Build Signals
Build catches missing extern symbols and initializer type errors. Runtime signals are offload acceptance/rejection per namespace and extack messages from action-specific parsers after lookup succeeds.

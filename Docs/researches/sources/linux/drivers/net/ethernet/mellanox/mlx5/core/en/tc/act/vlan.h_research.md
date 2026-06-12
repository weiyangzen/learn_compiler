# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan.h

## Purpose
Declares VLAN action helper APIs shared by mirred, VLAN, and VLAN mangle action parsing.

## Important APIs and Data Structures
Forward-declares `struct pedit_headers_action` and declares helpers for VLAN rewrite, VLAN push actions derived from VLAN netdevices, and VLAN pop actions derived from filter-device nesting.

## Control Flow
The header contains declarations only. It defines the shared contract that helpers mutate `struct mlx5_flow_attr`, output device pointers, action bits, and pedit parse state.

## Dependencies
Includes `net/flow_offload.h` and `en/tc_priv.h`.

## Integration Points
Included by `vlan.c`, `vlan_mangle.c`, and `mirred.c`. It lets forwarding logic add implicit VLAN push/pop actions around representor forwarding.

## Risks
Helper callers must pass valid eswitch flow attributes and extack storage. VLAN rewrite relies on pedit parse storage being initialized.

## Test/Build Signals
Compile-time signal is consistent helper prototypes. Runtime signal is successful explicit and implicit VLAN action offload.

# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/helper.h

## Purpose
This header declares shared helper entry points for Mellanox mlx5 E-Switch ACL table and rule management. It is the small common contract used by legacy and offload ingress/egress ACL implementations.

## Important APIs/Data Structures
- `esw_acl_table_create()` creates a vport ACL flow table in a supplied namespace with a specified size.
- `esw_acl_egress_table_destroy()`, `esw_acl_egress_vlan_destroy()`, and egress VLAN group helpers tear down egress ACL state.
- `esw_egress_acl_vlan_create()` creates a VLAN-oriented egress ACL rule with an optional forward destination and flow action.
- `esw_acl_ingress_table_destroy()` and `esw_acl_ingress_allow_rule_destroy()` provide shared ingress cleanup.
- The header depends on `struct mlx5_eswitch`, `struct mlx5_vport`, `struct mlx5_flow_table`, and `struct mlx5_flow_destination` from the mlx5 eswitch/flow-steering model.

## Control Flow
The file contains no executable logic. Setup files include it, call `esw_acl_table_create()` before installing flow groups/rules, and call the destroy helpers during unwind and final cleanup.

## Dependencies
- Includes `eswitch.h` for vport and eswitch declarations.
- Uses mlx5 flow-steering types that are implemented outside this header, especially in the ACL helper implementation and flow-steering core.

## Integration Points
- `ingress_lgcy.c` uses ingress table and allow-rule cleanup helpers.
- `ingress_ofld.c` uses the same ingress helpers around offload ACL setup.
- Egress legacy/offload ACL files use the egress prototypes declared here.
- Higher-level legacy/offloads mode code relies on these helpers through the ACL setup wrappers.

## Risks
- Helper ownership is implicit: callers must know which fields in `vport->ingress` or `vport->egress` are initialized before destroying them.
- A mismatch between table size/group layout in callers and helper implementation would surface as hardware flow insertion failures.
- Since the header only declares functions, build breakage can hide until a configuration compiles the matching C files.

## Test/Build Signals
- Compile coverage should include `CONFIG_MLX5_ESWITCH` paths and both legacy/offload ACL users.
- Runtime signals are mlx5 flow table creation errors and vport ACL setup failures emitted by caller files.

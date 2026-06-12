# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/fs.h

## Purpose
Defines mlx5e flow-steering table structures, flow table levels/priorities, steering feature APIs, and accessor helpers for the opaque flow-steering object.

## Important APIs/Data Structures
- `struct mlx5e_flow_table`, `struct mlx5e_l2_rule`, `struct mlx5e_promisc_table`, and `struct mlx5e_l2_table` model core NIC steering tables and rules.
- Enums define TC, promisc, VLAN, L2, TTC, UDP, ANY, ARFS, TLS, and IPsec/PSP flow-table levels.
- APIs cover TTC setup, flow steering create/destroy, VLAN/L2/trap operations, ARFS, ethtool steering, and component getters/setters.
- `fs_err/fs_dbg/fs_warn` macros route diagnostics through the mlx5 core device.

## Control Flow
The header defines contracts rather than implementation. Callers create flow steering, configure TTC and feature tables, update VLAN/L2 state, add traps, and eventually destroy feature tables in reverse.

## Dependencies
Depends on mlx5 modify-header support, TTC library, netdev features, flow namespace/table handles, and Kconfig-selected accelerators.

## Integration Points
Shared by mlx5e flow steering, ethtool RXNFC, ARFS, TC, TLS/IPsec/PSP acceleration, TT redirect, and trap code.

## Risks
Flow-table level constants must avoid collisions across features. Conditional stubs return `-EOPNOTSUPP` for disabled ARFS, so callers must handle feature absence. Getter/setter APIs hide internal ownership; misuse can leak or double-destroy feature tables.

## Test/Build Signals
Compile across combinations of ARFS, TLS, IPsec, PSP, and RXNFC. Runtime signals are successful netdev steering setup, VLAN/L2 updates, TTC routing, and feature-specific flow installation/removal.

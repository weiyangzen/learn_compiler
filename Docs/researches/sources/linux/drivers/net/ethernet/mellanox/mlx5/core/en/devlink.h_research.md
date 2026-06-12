# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/devlink.h

## Purpose
Declares mlx5e Ethernet devlink helper APIs for devlink object and port lifetime management.

## Important APIs/Data Structures
- Includes `en.h` for `struct mlx5e_dev`.
- Declares create/destroy helpers and devlink-port register/unregister functions.

## Control Flow
No standalone flow. Callers create the mlx5e devlink wrapper, register the port after netdev context is available, unregister the port, and destroy the devlink during teardown.

## Dependencies
Depends on net devlink headers and mlx5e Ethernet structures.

## Integration Points
Included by Ethernet devlink implementation and mlx5e netdev lifecycle code.

## Risks
Misordered calls can leak devlink instances or leave devlink ports associated with destroyed netdevs.

## Test/Build Signals
Compile verifies prototypes. Runtime validation is devlink port visibility and teardown cleanliness.

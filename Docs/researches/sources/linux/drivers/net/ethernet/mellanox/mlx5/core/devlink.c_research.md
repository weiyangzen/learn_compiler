# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/devlink.c

## Purpose
Implements mlx5 core devlink operations: firmware flashing/info, reload and firmware activation, traps, driverinit parameters, and devlink object allocation.

## Important APIs/Data Structures
- `mlx5_devlink_ops` supplies flash, info, reload, eswitch, SF, and trap callbacks.
- `mlx5_devlink_params[]` plus ETH/RDMA/vnet/PCIe-congestion/max-MAC parameter tables register driverinit configuration.
- `struct mlx5_devlink_trap` instances track action and devlink trap item in `dev->priv.traps`.
- Public helpers include `mlx5_devlink_alloc()`, `mlx5_devlink_params_register()`, and trap report/action getters.

## Control Flow
Info collection reads VPD serials and firmware versions. Reload down rejects unsafe states, unloads or activates firmware, and reload up reloads the driver and verifies firmware completion as needed. Trap registration installs generic L2 drop traps; action changes notify mlx5 listeners and roll back on `NOTIFY_BAD`. Parameter registration is staged with reverse-order unwind labels.

## Dependencies
Depends on devlink core, firmware reset/flash helpers, eswitch QoS and SF hooks under Kconfig, mlx5 capabilities, PCI VPD, LAG/multiport state, and NV parameter registration.

## Integration Points
Core probe allocates this devlink object and registers params/traps. Ethernet, RDMA, vDPA, eswitch, and firmware-reset code consume its params or callbacks.

## Risks
Reload paths coordinate firmware reset, PCI health, driver unload/load, and lightweight mode; incomplete unwind can leave driver state inconsistent. Trap action changes are blocked in switchdev mode. Parameter validators must match firmware capabilities and driver expectations because values are driverinit-scoped.

## Test/Build Signals
Compile with devlink and relevant mlx5 options. Runtime signals include `devlink dev info`, firmware flash/reload behavior, trap list/action changes, parameter registration/unregistration, and clear extack messages for rejected values.

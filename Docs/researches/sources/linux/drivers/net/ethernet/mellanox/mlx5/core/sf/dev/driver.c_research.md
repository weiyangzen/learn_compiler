# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/driver.c

## Purpose
This file implements the auxiliary bus driver that probes `mlx5_sf_dev` devices into child mlx5 core devices. It maps the SF BAR, initializes the child core device, links peer devlink state back to the parent, and handles remove/shutdown.

## Important APIs/Data Structures
The exported lifecycle APIs are `mlx5_sf_driver_register()` and `mlx5_sf_driver_unregister()`. Internal callbacks are `mlx5_sf_dev_probe()`, `mlx5_sf_dev_remove()`, and `mlx5_sf_dev_shutdown()`. The `auxiliary_driver` matches `MLX5_ADEV_NAME "." MLX5_SF_DEV_ID_NAME`. Probe fills fields in the child `mlx5_core_dev`, including `coredev_type = MLX5_COREDEV_SF`, parent pointer, auxiliary index, PCI pointer, BAR address, and device pointer.

## Control Flow
Probe allocates devlink, initializes child mlx5 core state, maps the SF interface segment, publishes the child devlink to the parent through a blocking notifier, then calls either lightweight or full mlx5 init depending on whether the parent is an eswitch manager. Remove sets `MLX5_BREAK_FW_WAIT`, drains health work, uninitializes lightweight/full device state, unmaps BAR, uninitializes the core device, and frees devlink. Shutdown breaks waits, drains health work, and unloads the child.

## Dependencies
The file depends on auxiliary bus APIs, mlx5 devlink allocation/free helpers, mlx5 core initialization paths, PCI BAR mapping, health workqueue draining, eswitch-manager detection, and parent blocking notifier chains.

## Integration Points
`sf/dev/dev.c` creates the auxiliary devices this driver binds to. `sf/devlink.c` handles the peer devlink event so the devlink port can reference the child devlink. Main mlx5 module init/exit registers and unregisters the auxiliary driver.

## Risks
Probe has multiple staged resources; every error path must unwind devlink, core init, and ioremap correctly. The peer devlink notifier expects an unregistered devlink instance. Lightweight init is only for local SFs managed by an eswitch manager; using the wrong path can over-initialize or under-initialize child devices.

## Test/Build Signals
Build requires `CONFIG_MLX5_SF` and auxiliary bus support. Runtime signals include successful auxiliary probe, child devlink visibility, lightweight versus full probe behavior, remove without firmware waits hanging, and shutdown unload behavior.

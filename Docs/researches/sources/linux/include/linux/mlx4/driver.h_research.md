# Research: sources/linux/include/linux/mlx4/driver.h

## Purpose
This header defines mlx4 auxiliary-driver registration and event-notifier interfaces used by protocol drivers layered on top of `mlx4_core`.

## Important APIs/Data Structures
`MLX4_ADEV_NAME` names the core auxiliary device, and `MLX4_MAC_MASK` masks 48-bit MAC values. `enum mlx4_dev_event` lists device, port, management, and slave lifecycle events. `struct mlx4_adrv` embeds `struct auxiliary_driver`, protocol type, and flags. APIs register/unregister auxiliary drivers, register/unregister event notifiers, and retrieve a devlink port.

## Control Flow
Protocol modules register an `mlx4_adrv`, are matched through the auxiliary bus, then subscribe to core device events with notifier blocks. Core code emits events such as port up/down, catastrophic errors, and slave lifecycle changes.

## Dependencies
It includes devlink, auxiliary bus, notifier, and mlx4 device definitions. It depends on `enum mlx4_protocol` from `device.h`.

## Integration Points
This is the binding layer between mlx4 core and consumers such as Ethernet and InfiniBand drivers. It also exposes devlink port lookup for protocol-specific management surfaces.

## Risks
Notifier callbacks must tolerate asynchronous device state changes and teardown ordering. Auxiliary driver flags such as bonding support must match protocol capabilities. Notifier unregister must be paired with register to avoid dangling callbacks.

## Test/Build Signals
Build signals come from mlx4 protocol modules. Runtime signals include auxiliary probe/remove, event notifier delivery, port reinit handling, catastrophic error handling, and devlink port retrieval.

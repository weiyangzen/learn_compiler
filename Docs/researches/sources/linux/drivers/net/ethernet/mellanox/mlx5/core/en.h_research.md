# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en.h

## Purpose
Central Ethernet header for mlx5e, defining data-path/control structures, constants, feature/profile contracts, and public netdev helper prototypes.

## Important APIs/Data Structures
- `struct mlx5e_rq`, `struct mlx5e_channel`, and `struct mlx5e_channels` describe RX queues, per-channel state, and channel collections.
- `struct mlx5e_priv` is the primary netdev private state linking queues, flow steering, stats, work items, reporters, accelerators, and profile state.
- `struct mlx5e_profile` defines profile operations for init, cleanup, RX/TX setup, enable/disable, stats, carrier, and TIS selection.
- Macros cover MTU conversion, metadata EtherType, XDP sizing, channel states, and profile feature checks.

## Control Flow
As a header, control flow is in inline helpers and callback contracts. Runtime modules populate these structures during netdev creation, then profile callbacks and queue operations drive the actual lifecycle.

## Dependencies
Depends on broad kernel networking, XDP, DIM, mlx5 command/port/vport/transobj/fs headers, and many local mlx5e headers.

## Integration Points
Included by most mlx5e Ethernet implementation files. It is the shared contract between netdev setup, channels, flow steering, health reporters, ethtool, XDP, PTP, DCB, and accelerator modules.

## Risks
This is a high-blast-radius header: structure layout changes affect data-path performance, cache layout, and many compile units. Fields are split between data path and control path, so careless additions can hurt cache locality or synchronization assumptions.

## Test/Build Signals
Build failures across mlx5e are the primary signal for API drift. Runtime signals include successful netdev creation, channel open/close, XDP/AF_XDP behavior, stats updates, and profile transitions.

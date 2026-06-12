# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/channels.h

## Purpose
Declares mlx5e channel collection helper APIs used outside the channel implementation.

## Important APIs/Data Structures
- Forward-declares `struct mlx5e_channels`.
- Declares RQN accessors for regular, XSK, and PTP receive queues.
- Declares RX/TX DIM change and toggle functions.

## Control Flow
No standalone flow. Callers use these helpers to query channel state or apply DIM settings to all queues.

## Dependencies
Depends on kernel basic types and mlx5e channel structures from including translation units.

## Integration Points
Included by mlx5e control paths that manipulate channel collections without needing direct access to all channel internals.

## Risks
The header exposes only narrow helpers; misuse risk is mainly invalid channel indices passed to the implementation.

## Test/Build Signals
Compile catches signature drift. Runtime signals come from `channels.c` helper behavior during queue and DIM operations.

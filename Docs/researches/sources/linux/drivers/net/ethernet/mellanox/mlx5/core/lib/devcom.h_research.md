# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/devcom.h

## Purpose
Declares the mlx5 devcom public interface for grouping related devices by component ID and match key, broadcasting events, and iterating peers.

## Important APIs/Data Structures
`union mlx5_devcom_match_key` supports a scalar or byte-buffer key. `struct mlx5_devcom_match_attr` combines flags, key, and optional net namespace. `enum mlx5_devcom_component` lists ESW offloads, MPV, HCA ports, SD group, shared clock, and count. The header defines the event handler type, opaque device/component handles, register/unregister APIs, event send, readiness, peer iteration macros, RCU peer iteration, and component lock helpers.

## Control Flow
The peer iteration macros expand into repeated calls to `mlx5_devcom_get_next_peer_data()` or its RCU variant. Callers are expected to bracket normal iteration with begin/end so the component read lock is held.

## Dependencies
Includes `linux/mlx5/driver.h` and uses kernel `BIT()`, network namespace pointers, and mlx5 core device types.

## Integration Points
Subsystems use this header to discover peer mlx5 functions and synchronize shared resources. It is a key integration point for shared clock registration, MPESW locking, and MPV RoCE IPsec alias setup.

## Risks
The API exposes opaque `void *data`, so type safety is caller-managed per component. Iteration macros require correct locking discipline. Match key size is fixed at 32 bytes, so future larger identifiers need a new contract.

## Test/Build Signals
Compile all devcom users and verify component IDs remain within `MLX5_DEVCOM_NUM_COMPONENTS`. Runtime tests should exercise peer iteration macros and readiness semantics through a multi-device setup.
